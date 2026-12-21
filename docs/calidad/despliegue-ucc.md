# Despliegue en el servidor de la UCC: runbook

B7 del [plan de mejoras post-despliegue](../Plan%20de%20mejoras%20post-despliegue%20UCC%20y%20respuestas%20de%20Facundo.md)
(29/10/2026). Cómo se levanta METIS en el servidor, qué tiene que tener el `.env`, cómo se verifica y qué hacer
cuando algo falla. Decisión de fondo: [DECISIÓN 083](../decisiones/decision083.md). El despliegue efímero de CI y de
la demo es otro: [despliegue-y-e2e.md](despliegue-y-e2e.md).

**Por qué este documento existe.** Los defectos de la evaluación del 29/10/2026 (D-UCC-01 a 04,
[registro-defectos.md](registro-defectos.md)) no los podía detectar ni el CI ni el despliegue efímero: aparecen solo
con la red, el DNS y el relay reales de la UCC. El despliegue real es un nivel de prueba propio.

## 1. Servidor y archivos

- **Host:** `<IP-SERVIDOR>`, usuario `<USUARIO-SERVIDOR>`. IT administra el host y se entra por el medio que habilita
  IT. Docker y Compose están instalados.
- **Directorio del compose:** `<CARPETA-METIS>`, el clon del repo. Además de lo versionado tiene cuatro cosas que no
  están en git: el `.env` (§2), `respaldos/` (los volcados de la base, §5), `certs/` (el certificado, §3.1) y
  `nginx/ucc-local/real-ip.conf` (la IP del proxy, §3.1). Sin este último se pierde la IP real del cliente sin ningún
  error.
- **Qué archivos de compose se usan.** Tres, encadenados con `COMPOSE_FILE` en el `.env`, así cualquier `docker compose`
  hecho en ese directorio los toma sin acordarse de nada:

  ```
  COMPOSE_FILE=docker-compose.yml:docker-compose.ci.yml:docker-compose.ucc.yml
  ```

  `docker-compose.ci.yml` es la configuración "de producción" (sin `--reload`, sin bind mount, sin puertos de base y
  backend) y `docker-compose.ucc.yml` agrega lo propio del servidor (DECISIÓN 083). Con el HTTPS (§3.1) se suma un
  cuarto, `docker-compose.ucc-tls.yml`.
- **Rama del servidor:** `staging`. Hasta el 09/11/2026 era `deploy/ucc`, que llevaba lo de la UCC que depende de
  terceros (IT, el proxy externo); se integró a `staging` (#156) y se borró. `main` recibe `staging` solo cuando lo disponen
  los directores del proyecto. En el servidor, la primera vez: `git fetch --prune && git checkout staging && git pull`
  (la rama local `deploy/ucc` puede borrarse con `git branch -d deploy/ucc`).
- **Disco:** antes de reconstruir imágenes, `df -h /`; si hace falta, `docker image prune -f`.

## 2. `.env` esperado (sin valores)

`docker-compose.ci.yml` lleva la configuración de la app y `docker-compose.ucc.yml` la del servidor, así que en el
`.env` quedan los secretos y los valores propios del servidor:

| Variable | Valor esperado | Nota |
|---|---|---|
| `COMPOSE_PROJECT_NAME` | `metis` | El nombre del volumen de la base es `metis_postgres_data`: si cambia, la base "desaparece" |
| `COMPOSE_FILE` | los tres archivos (§1) | |
| `METIS_CI_DB_PASSWORD` | la clave con la que se creó la base | Postgres **ignora** `POSTGRES_PASSWORD` si el volumen ya existe: no cambiarla acá sin cambiarla en la base |
| `METIS_CI_JWT_SECRET` | cadena aleatoria larga | Cambiarla cierra todas las sesiones |
| `SMTP_PASSWORD` | credencial de IT | Obligatoria: sin ella el compose no arranca. Cargarla con `read -s`, entre comillas simples |
| `SMTP_HOST` | **obligatoria**: `<HOST-RELAY>` | No `<HOST-RELAY-ALIAS>`: el certificado del relay no lo cubre (D-UCC-01, DECISIÓN 034) |
| `SMTP_USER`, `SMTP_PORT`, `SMTP_FROM_ADDRESS` | `SMTP_USER` **obligatoria**: `<USUARIO-RELAY>`. Las otras dos, opcionales: `587` y `metis-noreply@ucc.edu.ar` | `SMTP_FROM_ADDRESS` distinta de `SMTP_USER` (DECISIÓN 034, bug 2) |
| `METIS_URL` | **obligatoria**: `<URL-METIS>` | La del proxy externo, la que abre la gente: es el link de los mails y el origen de CORS. Sin barra final |
| `METIS_ENV` | opcional, por defecto `development` (solo lo lee `docker-compose.ucc-tls.yml`) | `production` pone la cookie con `Secure`: solo cuando nadie entre por `http://` directo (el login por la IP quedaría muerto) |

Un valor de relleno sin reemplazar (`SMTP_PORT=PUERTO_REAL`, por ejemplo) hace caer el backend en bucle con
`ValueError` al arrancar. `docker compose config` muestra lo que se va a aplicar, con los secretos incluidos: no
pegar su salida en ningún lado.

Si falta una de las variables obligatorias, `docker compose` corta en `up`, `ps`, `logs`, `config` y `restart`. `exec` y el
respaldo no dependen de ellas mientras `COMPOSE_PROJECT_NAME` esté en el `.env` (probado con Compose 5.8.1).

## 3. Levantar y redesplegar

```bash
cd <CARPETA-METIS>
git pull                                             # rama staging
docker compose up -d --build
docker compose exec backend alembic upgrade head     # nada lo corre solo
docker compose ps
```

- Un cambio en `.env` se aplica con `docker compose up -d backend`, **no** con `restart`: `restart` no relee el
  `env_file` ni las variables.
- **Cambiar la red de Docker** (la primera vez que se aplica la subred fija de D-UCC-04): `docker compose down`, **sin
  `-v`** (con `-v` se borra la base), y `docker compose up -d`. Después, `ip route` tiene que mostrar `10.250.0.0/24`
  y no `<RANGO-RED-UCC>`. Si el sitio da 502 al volver, `docker compose restart nginx`.
- Todos los servicios tienen `restart: unless-stopped`: después de un reinicio del servidor vuelven solos, siempre que
  Docker arranque con el host (`systemctl is-enabled docker`). Un `docker compose stop` los deja parados hasta el
  próximo `up`.
- **Antes de redesplegar:** un respaldo (§5) y las cuentas de la demo a mano. Los tokens de verificación viven en
  memoria del backend (H8): cada recreación del backend deja sin verificar a quien se registró y no terminó. No
  redesplegar la víspera de la defensa.
- **Antes de `up`, si `docker compose config` falla,** el mensaje dice qué variable falta o qué línea del YAML está
  mal. No avanzar hasta que valide.

### 3.1 Activar el HTTPS (autofirmado, detrás del proxy externo)

DECISIÓN 083, addendum del 04/11/2026. IT publica el sitio detrás de un proxy externo y pidió HTTPS con
certificado autofirmado para el tramo entre el proxy y el servidor, en un puerto nuevo.

```bash
cd <CARPETA-METIS>
git fetch && git checkout staging && git pull
scripts/generar-cert-ucc.sh <IP-SERVIDOR> 3650 <DOMINIO-METIS>   # crea certs/metis.crt y metis.key
# En el .env: sumar el cuarto archivo a COMPOSE_FILE y poner METIS_URL=<URL-METIS>
#   COMPOSE_FILE=docker-compose.yml:docker-compose.ci.yml:docker-compose.ucc.yml:docker-compose.ucc-tls.yml
printf 'set_real_ip_from %s;\n' '<IP-PROXY>' > nginx/ucc-local/real-ip.conf   # la IP del proxy, fuera de git
docker compose config > /dev/null && echo "compose valida"             # sin pegar su salida en ningún lado
docker compose up -d --build
docker compose exec backend alembic upgrade head   # después del build: las migraciones viajan en la imagen
docker compose exec nginx nginx -t
curl -sk -o /dev/null -w '%{http_code}\n' https://localhost:4443/ping   # 200 por el 4443 (GET: con -I da 405)
curl -s -o /dev/null -w '%{http_code}\n' http://localhost/ping              # 200: el 80 sigue sirviendo (sin redirigir)
echo | openssl s_client -connect localhost:4443 -servername localhost 2>/dev/null | openssl x509 -noout -subject -ext subjectAltName
```

Después se le avisa a IT que el **4443** está expuesto (el puerto que pidió), para que repunte el proxy y abra el
firewall hacia la VM. **No** poner una redirección del 80 al 4443 antes de eso: mientras el proxy entre por el 80, se
arma un bucle. Con el proxy ya apuntando al 4443: (1) la IP del proxy va en `nginx/ucc-local/real-ip.conf`: recrear
nginx con `docker compose up -d --force-recreate nginx` (un `restart` no relee el montaje) y comprobar en
`docker compose logs nginx` que el primer campo de cada línea es la IP del cliente y no la del proxy; (2) dejar una
pausa del stream abierta 3 minutos a través del proxy externo (Etapa 2, sin elegir distribución): el backend manda un
latido cada 20 s para que el tope de 100 s del proxy externo no la corte, y esto lo confirma. Recién cuando nadie entre
por `http://` directo, `METIS_ENV=production`.

Si el proxy externo responde con un error de certificado o de conexión: revisar que `certs/` esté, que nginx haya
arrancado y que el 4443 responda desde el servidor.

## 4. Verificación después de cada redespliegue

1. **Sonda desde la wifi del campus** (una notebook, no desde el servidor):
   `python sonda_metis.py --base <URL-METIS>`. Es la dirección que usan las personas, así que la corrida formal va
   contra el dominio. Una segunda corrida con `--base http://<IP-SERVIDOR>` verifica el servidor sin el proxy externo.
   Tiene que llegar a Etapa 1 y 2 hasta el ranking y a la pausa por atípico con `serie_con_atipico.csv`.
2. **Smoke del repo** (B6), desde el contenedor del backend, contra nginx y con una cuenta de smoke propia:

   ```bash
   scripts/seed-dev-user.sh smoke@ucc.edu.ar '<clave>'      # una sola vez
   scripts/seed-dev-user.sh smoke2@ucc.edu.ar '<clave>'     # test_aislamiento.py usa dos usuarios
   docker compose run --rm --no-deps \
     -e SMOKE_BASE_URL=http://nginx -e METIS_REQUIRE_SMOKE=1 \
     -e SMOKE_EMAIL=smoke@ucc.edu.ar -e SMOKE_EMAIL_2=smoke2@ucc.edu.ar -e SMOKE_PASSWORD='<clave>' \
     backend pytest -m smoke tests/smoke -v
   ```

3. **SMTP:** registrar una casilla real `@ucc.edu.ar` → 201, llega el mail (mirar también spam), el link verifica, el
   login entra. Si el registro devuelve 500 con `AUTH_VERIFICATION_EMAIL_FAILED`, el motivo está en
   `docker compose logs --tail 80 backend` (el error de TLS, de red o de timeout sale con código, D-UCC-02). Para
   aislar la causa sin pasar por la app, desde el contenedor:

   ```bash
   docker compose exec -T backend python -c "import socket,time; t=time.time(); s=socket.create_connection(('<HOST-RELAY>',587),timeout=10); print('conecta en', round(time.time()-t,2), 's'); print(s.recv(200))"
   ```

   Tiene que mostrar un banner `220`. Un `TimeoutError` es el firewall (pedir a IT la regla de salida del servidor hacia
   el relay por el 587); un `535` es la contraseña del `.env`.

## 5. Respaldo de la base (B5)

`scripts/respaldo-db.sh` hace `pg_dump` dentro del contenedor, lo comprime en `respaldos/` y borra los de más de 7 días
(`RETENCION_DIAS`). Como `COMPOSE_FILE` está en el `.env`, alcanza con ejecutarlo en el directorio del compose. Cron
del usuario `<USUARIO-SERVIDOR>`, todos los días a las 3:

```cron
0 3 * * * cd <CARPETA-METIS> && scripts/respaldo-db.sh >> respaldos/cron.log 2>&1
```

**Restauración de prueba** (en una base aparte, sin tocar la de producción):

```bash
docker compose exec -T postgres sh -c 'createdb -U "$POSTGRES_USER" metis_restauracion'
gunzip -c respaldos/metis_<fecha>.sql.gz | docker compose exec -T postgres sh -c 'psql -q -U "$POSTGRES_USER" -d metis_restauracion'
docker compose exec -T postgres sh -c 'psql -U "$POSTGRES_USER" -d metis_restauracion -c "select count(*) from analyses"'
docker compose exec -T postgres sh -c 'dropdb -U "$POSTGRES_USER" metis_restauracion'
```

Probado el 29/10/2026 contra el despliegue de `scripts/deploy-local.sh`: `users`, `analyses`, `analysis_results` y
`alembic_version` con los mismos conteos en la base original y en la restaurada. **Falta repetirlo en el servidor.**

## 6. Contingencias

| Síntoma | Causa probable | Qué hacer |
|---|---|---|
| Registro 500 con `AUTH_VERIFICATION_EMAIL_FAILED`, log con `SSLCertVerificationError` | `SMTP_HOST` con un nombre que el certificado no cubre | `SMTP_HOST=<HOST-RELAY>` y `docker compose up -d backend` (§2, D-UCC-01) |
| Registro 500 con `TimeoutError` en el log, o el navegador espera y corta | El 587 hacia `<IP-RELAY>` bloqueado, o el relay lento (el backend corta a los 20 s) | Prueba de conexión del §4.3; si no conecta, pedir a IT la regla del firewall |
| Registro 500 con `SMTPAuthenticationError 535` | La contraseña del `.env` no es la vigente | Recargarla con `read -s -p "Password SMTP: " P` y escribirla entre comillas simples; `docker compose up -d backend`. No pegarla en capturas ni chats |
| Backend en bucle de reinicios, `ValueError` en el log | Una variable del `.env` con un valor de relleno (`SMTP_PORT=PUERTO_REAL`) | Corregir el valor y `docker compose up -d backend` |
| IT no llega a la VM (ni ping ni el puerto 80) aunque las reglas y la ruta están bien | La red de Docker se solapa con el rango de la ruta de IT (`<RANGO-RED-UCC>`, D-UCC-04) | `ip route`: no debe haber `<RANGO-RED-UCC>`. Si está, la subred fija no se aplicó: `docker compose down` (sin `-v`) y `up -d` (§3) |
| Desde el campus no llega Etapa 2 ni el modal de atípico; `/ping` anda | La red retiene la respuesta HTTP hasta que termina (D-UCC-03): la mitigación de IT dejó de aplicarse | Pedir a IT que la revise; la solución de fondo es HTTPS (§3.1) |
| El proxy externo responde con un error de certificado | Falta el certificado del servidor o nginx no arrancó | El certificado debe estar en `certs/` y nginx arrancado |
| `nginx` se reinicia en bucle tras sumar el cuarto archivo | Falta `certs/metis.crt` o `metis.key` | `scripts/generar-cert-ucc.sh <IP-SERVIDOR> 3650 <DOMINIO-METIS>` y `docker compose up -d nginx`; sin certificado, sacar `docker-compose.ucc-tls.yml` de `COMPOSE_FILE` |
| El stream de Etapa 2 se corta a los ~100 s en pausa solo a través del proxy externo | Tiempo de inactividad del proxy; el backend manda un latido (`: latido`) cada 20 s | Verificar que el backend desplegado tiene el latido (`INTERVALO_LATIDO` en `services/analysis_service.py`); `curl -N` al stream desde el servidor muestra los comentarios; si llegan y aun así se corta, hablarlo con IT |
| El login responde 200 pero no queda sesión | Solo con HTTPS: cookie con `Secure` servida por HTTP | Entrar por `https://`. Con el servidor en HTTP, `ENV` tiene que seguir en `development` |
| `git checkout deploy/ucc` aborta con "untracked working tree files would be overwritten: docker-compose.ucc.yml" | El servidor tenía un `docker-compose.ucc.yml` armado a mano antes de que existiera el versionado | `mv docker-compose.ucc.yml ~/docker-compose.ucc.yml.manual`, `git checkout deploy/ucc`, `git pull` y `diff` entre los dos. El versionado exige `METIS_URL`, `SMTP_HOST` y `SMTP_USER` en el `.env` (sin valor por defecto) |
| `docker compose` falla o el `.env` tiene líneas con comandos adentro | Se pegó un bloque de comandos con el editor (`nano`) abierto: lo que seguía se tipeó dentro del archivo | Salir sin guardar (`Ctrl+X`, `N`). No abrir un editor en medio de un bloque pegado: cambiar variables con `sed -i` y revisar la estructura sin mostrar los valores con `sed -E 's/=.*/=<oculto>/' .env`. Hacer un respaldo antes (`cp .env .env.bak && chmod 600 .env.bak`) y borrarlo después |
| Varios comandos pegados juntos y los que siguen a un `docker compose exec` no se ejecutan | `docker compose exec` lee la entrada estándar y se come las líneas pegadas | Correr los comandos de a uno, o agregar `-T` y `< /dev/null` al `exec` |
| `curl -I` a `/ping` responde 405 | `/ping` solo acepta GET y `-I` manda HEAD | `curl -s -o /dev/null -w '%{http_code}\n' http://localhost/ping` (200) |
| METIS no vuelve después de un reinicio del servidor | Docker no arranca con el host, o se levantó sin los tres archivos | `systemctl is-enabled docker`; `docker compose up -d` en `<CARPETA-METIS>` (§1) |
| Las cuentas sin verificar no reciben el link después de reiniciar el backend | Los tokens de verificación viven en memoria del proceso (H8) | Limitación conocida (B8, v2). Mientras tanto: borrar la cuenta con `scripts/clean-dev-user.sh` y que se registre de nuevo, o sembrarla con `scripts/seed-dev-user.sh` |
| `GET /history/` responde 500 `UndefinedColumnError` | Migraciones sin aplicar | `docker compose exec backend alembic upgrade head` |
| `no space left on device` al construir | Disco casi lleno | `df -h /`, `docker image prune -f` y reintentar. Un `unmount ... device or resource busy` de containerd es transitorio: reintentar |
| El certificado del relay vence | Lo renueva IT | Confirmar con IT la renovación; la fecha está registrada fuera del repo |

**La defensa de la tesis no depende de este servidor.** Se presenta desde Docker en la notebook, con
`scripts/deploy-local.sh` ([despliegue-y-e2e.md](despliegue-y-e2e.md)), porque el servidor de la UCC queda sujeto a su
disponibilidad y a su velocidad. Ese camino usa solo `docker-compose.yml` y `docker-compose.ci.yml`: nada de lo de este
documento (`docker-compose.ucc*.yml`, HTTPS, el proxy externo) interviene, y los mails de verificación y de recuperación los
captura Mailpit en http://localhost:8025. El servidor de la UCC es un despliegue adicional, no el que se presenta.

## 7. Pendiente en el servidor (no se hace desde el repo)

- [x] A1: `SMTP_HOST=<HOST-RELAY>`; registro, mail, verificación y login probados el 30/10/2026.
- [x] D-UCC-04: la subred fija se aplicó en el servidor (`ip route` sin una ruta de Docker que coincida con la
      interna de IT).
- [x] Aplicar el override versionado y activar el HTTPS autofirmado (07/11/2026, rama `deploy/ucc`): certificado
      generado, `COMPOSE_FILE` con el cuarto archivo, redespliegue, migración `007` (`alembic current` en `007 (head)`),
      `nginx -t` correcto, `/ping` responde 200 por el 80 y por el 4443, el certificado trae la IP y `<DOMINIO-METIS>`,
      el log del backend sin errores y la subred `10.250.0.0/24` en su lugar. Transcripción de las capturas en
      `evidencia/despliegue-ucc-07-11-2026/verificacion-https.txt`.
- [ ] Confirmar que el `.env` tiene `METIS_URL=<URL-METIS>` (`grep -c '^METIS_URL=' .env` da 1): de ahí
      salen el origen CORS y los links de los mails.
- [ ] Probar por `<URL-METIS>`: registro, mail, análisis completo y una pausa de Etapa 2 abierta 3 minutos (el latido
      contra el tope de 100 s del proxy externo).
- [ ] Pendientes con IT, registrados fuera del repo. Después, la sonda del §4.1.
- [ ] B3: reinicio controlado del servidor, con IT avisado (lo gestiona IT), para confirmar que todo vuelve solo y en
      orden.
- [ ] B4: hora del servidor (H12). Pendiente con IT, registrado fuera del repo.
- [ ] B5: cron del §5 y una restauración de prueba en el servidor.
- [ ] B6: cuentas de smoke y una corrida del §4.2.
- [ ] Pendientes de seguridad con IT, registrados fuera del repo.
- [ ] Corrida formal de `sonda_metis.py` desde la wifi del campus (§4.1) y guardado de la salida en
      `evidencia/despliegue-ucc-29-10-2026/`.

### Cómo se registran los pasos que se hagan después de la entrega

Los pendientes de arriba son pasos manuales en el servidor y dependen de IT; no bloquean la defensa, que corre en
Docker local. Los que se hagan después del 13/11/2026 se registran con un PR chico de solo documentación, sin tocar
código:

1. Guardar la salida de cada verificación en `evidencia/despliegue-ucc-<fecha>/`, sin secretos (si hay un `.env`, solo
   con `sed -E 's/=.*/=<oculto>/'`).
2. Tildar acá el paso con su fecha, igual que los marcados arriba.
3. Actualizar el estado de D-22 en `registro-defectos.md` y la fila del HTTPS en `pendientes-tecnicos.md`; si cambia lo
   que depende de IT, también la tabla "Estado al 09/11/2026" del plan de mejoras.

Hasta entonces, lo que figura como pendiente es el estado real, no un olvido.
