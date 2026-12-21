# DECISIÓN 034 — Correcciones de configuración SMTP encontradas en smoke test real: hostname y separación de identidad de remitente
**Fecha:** 20 de Julio de 2026
**Estado:** IMPLEMENTADO — verificado con envío real a casilla confirmada
**Nota (20/12/2026):** `<HOST-RELAY-ALIAS>` es el nombre recibido y `<HOST-RELAY>`, el que cubre el certificado. Desde esta fecha los valores propios del servidor viven en su `.env` y en `nginx/ucc-local/`, fuera del repo, porque el repo es público; la decisión técnica no cambia.

### Contexto
Al ejecutar el smoke test manual de [DECISIÓN 032](decision032.md) contra el relay real de la UCC (no mockeado, ver DECISIÓN 004, todavía pendiente de actualización formal sobre el mecanismo — esperando confirmación escrita de IT), aparecieron dos bugs de configuración que ningún test mockeado podía haber detectado, porque ambos dependen del comportamiento real del relay y de la entrega efectiva a un destinatario real.

---

### Bug 1 — Hostname SMTP no coincide con el certificado real

**Síntoma:** `ssl.SSLCertVerificationError: Hostname mismatch, certificate is not valid for '<HOST-RELAY-ALIAS>'`. La conexión TCP y el handshake TLS avanzaban, pero `aiosmtplib` — a diferencia de una verificación manual con `openssl s_client` sin la opción de validación de hostname, que no detectó el problema en una prueba de alcanzabilidad previa — sí valida estrictamente que el hostname de conexión coincida con el CN del certificado, como corresponde a cualquier cliente TLS serio.

**Diagnóstico:** el hostname literal de la comunicación de IT (`<HOST-RELAY-ALIAS>`) no es el mismo que el CN real del certificado del servidor (`<HOST-RELAY>`). Confirmado que es el mismo servidor físico, no dos servidores distintos: `nslookup <HOST-RELAY>` resuelve a `<IP-PUBLICA-RELAY-2>`, la misma IP contra la que ya se había validado el handshake TLS completo (certificado vigente, cadena de confianza válida) usando el hostname incorrecto.

**Alternativas evaluadas:**
- Deshabilitar la verificación de certificado en `aiosmtplib` para que `<HOST-RELAY-ALIAS>` conecte igual: descartado de plano. Elimina la protección contra ataques de intermediario sin que el cliente pueda detectarlo — inaceptable en un sistema que maneja una credencial institucional real, más aún de cara a la defensa ante el tribunal.
- Escalar a IT para que corrijan el hostname público o reemitan el certificado con el nombre correcto: descartado por ahora — el problema es resoluble sin intervención de terceros (usar el hostname que ya coincide con el certificado real), consistente con el criterio de agotar lo verificable antes de escalar.
- Usar el hostname que coincide con el certificado real (`<HOST-RELAY>`): elegida. Verificado contra la misma IP ya validada, sin ambigüedad.

**Implementación:** `SMTP_HOST=<HOST-RELAY>` en `.env`.

#### Verificación adicional de seguridad — antes de considerar el bug cerrado

**Duda planteada:** la comunicación de IT traía el hostname `<HOST-RELAY-ALIAS>` de forma explícita y textual. Que el certificado real presentado por el servidor correspondiera a un nombre distinto (`<HOST-RELAY>`) generó una duda legítima antes de dar el fix por cerrado: ¿el nombre corregido correspondía al mismo destino autorizado por IT, o existía el riesgo de estar conectando (con las mismas credenciales reales) a una infraestructura distinta, privada o más sensible, no comprendida en lo que IT había habilitado?

**Verificación 1 — ambas IPs de `<HOST-RELAY-ALIAS>` presentan el mismo certificado único.** `<HOST-RELAY-ALIAS>` resuelve por DNS a dos IPs (`<IP-PUBLICA-RELAY-1>` y `<IP-PUBLICA-RELAY-2>`). Se verificó el certificado TLS ofrecido por cada una por separado, mediante `openssl s_client` con SNI explícito al hostname literal (`-servername <HOST-RELAY-ALIAS>`) — no sólo la primera IP alcanzada por casualidad. Las dos presentan el certificado idéntico: mismo número de serie, mismo CN (`<HOST-RELAY>`), mismas fechas de validez. No existe, en ningún punto de la infraestructura a la que DNS dirige ese hostname, un certificado emitido para `<HOST-RELAY-ALIAS>`. Descarta la hipótesis de que una de las dos IPs fuera un servidor con identidad propia para el nombre dado por IT — es el mismo servicio respondiendo con una única identidad real en los dos casos.

**Verificación 2 — `<DOMINIO-RELAY>` confirmado como dominio institucional real de la UCC, por fuentes públicas independientes.** Sin depender de nada dicho por IT ni de nada documentado en este proyecto: la página institucional de Facebook de la Universidad Católica de Córdoba lista `info@<DOMINIO-RELAY>` como contacto oficial junto con `ucc.edu.ar`; el directorio de la Asociación Internacional de Universidades Jesuitas (IAJU) registra `www.<DOMINIO-RELAY>` como sitio web de la institución; y el contenido de `https://www.<DOMINIO-RELAY>/home/`, verificado en vivo, es el sitio real de la universidad — no una página ajena ni un placeholder. El uso conjunto de ambos dominios está documentado públicamente desde al menos 2016 (directorio de organismos, referencia indexada).

**Conclusión:** el alcance de acceso y las credenciales que dio IT no cambian — `<HOST-RELAY>` es el mismo destino físico, mismo puerto, mismas credenciales, sólo con el nombre técnico correcto en vez del nombre público que circuló de palabra. No hay evidencia de estar accediendo a infraestructura distinta, más sensible, o no autorizada.

**Pendiente de cortesía, no bloqueante:** informar a IT que el hostname que figura en su comunicación (`<HOST-RELAY-ALIAS>`) no coincide con la identidad de certificado de ningún servidor al que ese nombre resuelve — inconsistencia de su propia documentación interna, útil que la conozcan aunque no bloquee nada de este lado.

**Nota para cuando se actualice DECISIÓN 004:** el mecanismo confirmado por IT usa `<HOST-RELAY>`, no el literal `<HOST-RELAY-ALIAS>` que aparece en la comunicación de IT — vale la pena que la actualización de esa decisión lo aclare explícitamente, para que nadie repita el mismo error de conexión leyendo sólo el mail de IT.

---

### Bug 2 — Identidad de autenticación usada como identidad de remitente, mail perdido silenciosamente

**Síntoma:** `POST /register` devolvía `201` sin ninguna excepción, `aiosmtplib.send()` retornaba éxito, pero el mail nunca llegaba a la casilla real de destino — ni bandeja de entrada, ni spam, sin ningún rebote (`mailer-daemon`).

**Diagnóstico:** obtenido instrumentando manualmente `SMTP.execute_command()` de `aiosmtplib` para capturar el transcript crudo de la conversación SMTP (`EHLO`, `AUTH`, `MAIL FROM`, `RCPT TO`, `DATA`). El relay aceptaba el mensaje de punta a punta con códigos de éxito en cada paso, incluida la cola final (`2.0.0 Ok: queued as ...`) — el problema no estaba en la conexión, la autenticación, ni en ningún rechazo explícito del relay. La causa real: `email.py` armaba `message["From"] = _SMTP_USER`, y `_SMTP_USER` es `<USUARIO-RELAY>` — la identidad de autenticación contra el relay, un nombre de usuario sin dominio, no una dirección de mail válida. El envelope sender quedaba como `MAIL FROM:<<USUARIO-RELAY>>`, sin dominio.

**Hipótesis de causa raíz, no confirmada de forma exhaustiva pero consistente con toda la evidencia disponible:** un remitente sin dominio no tiene registro SPF que validar — el sistema de correo de destino (Google Workspace, per DECISIÓN 001) probablemente descarta el mensaje antes de la bandeja, sin generar rebote. Consistente con la ausencia total de rastro del mail en cualquier carpeta.

**Alternativas evaluadas:**
- Exigir que `SMTP_USER` sea siempre una dirección de mail válida en cualquier entorno: descartado. Acopla dos conceptos distintos — la identidad de login contra el relay y la identidad de remitente del mensaje — que en este mecanismo real (usuario de servicio `<USUARIO-RELAY>` sobre relay institucional) no son la misma cosa, a diferencia del mecanismo originalmente anticipado en DECISIÓN 004 (donde `SMTP_USER` iba a ser directamente `metis-noreply@ucc.edu.ar`, una cuenta de Gmail).
- Separar la identidad de autenticación de la identidad del remitente con una variable nueva: elegida. `SMTP_FROM_ADDRESS`, con el mismo patrón de guard ya existente para `SMTP_HOST`/`USER`/`PASSWORD` — `RuntimeError` explícito si falta, sin default silencioso.

**Implementación:** `email.py` usa `message["From"] = _SMTP_FROM_ADDRESS`, variable nueva leída de entorno. `SMTP_FROM_ADDRESS=metis-noreply@ucc.edu.ar` en `.env`/`.env.example`.

**Verificación:** confirmado en tres rondas del script de diagnóstico — remitente sin dominio (`<USUARIO-RELAY>`): aceptado por el relay, nunca entregado, confirmado por revisión directa de la casilla real. Con `SMTP_FROM_ADDRESS` separado: aceptado por el relay y, en la ronda final contra una casilla real confirmada (`legajo@ucc.edu.ar`), efectivamente entregado — mail recibido, token real extraído, ciclo `register` → `verify` → `login` → `me` completado de punta a punta.

**Riesgo residual, no bloqueante:** no se descarta que el relay tenga alguna política de autorización de remitente (que el usuario autenticado `<USUARIO-RELAY>` sólo pueda mandar como ciertas direcciones habilitadas) — no se topó con ningún rechazo en las pruebas realizadas, pero tampoco se probó deliberadamente con remitentes no autorizados para confirmar ese límite. El remitente elegido (`metis-noreply@ucc.edu.ar`) es el que ya estaba anticipado desde el diseño original y funcionó sin objeciones — no hay indicio de que sea un problema, sólo no está descartado con certeza absoluta.

**RESUELTO — 20/07/2026:** `tests/unit/auth/test_email.py` sí dependía de `message["From"] == SMTP_USER` en `_set_config()` — la suite estuvo rota desde la separación de `SMTP_FROM_ADDRESS` hasta este momento, sin que nadie la hubiera vuelto a correr en el medio (3 de 4 tests fallaban con `RuntimeError` antes de comparar nada). Corregido: `_set_config` ahora setea `SMTP_FROM_ADDRESS` con default distinto de `SMTP_USER` (`"metis-noreply@ucc.edu.ar"` vs `"metis"`), y se sumó `test_send_verification_email_from_es_independiente_de_smtp_user` (valores centinela deliberadamente distintos) más `test_send_verification_email_sin_from_address_lanza_runtimeerror_sin_llamar_aiosmtplib` (guard de `SMTP_FROM_ADDRESS` faltante, no cubierto antes). Suite de auth: 12/12 en verde. Suite completa del repo: 132 tests, 1 failure preexistente sin relación (gen_pareto MC, ver Fase 3 de auditoría), sin regresiones fuera de este alcance.

**Ver también:** [DECISIÓN 004](decision004.md) — mecanismo de envío, pendiente de actualización con el hostname correcto. [DECISIÓN 032](decision032.md) — orden de operaciones, ahora verificado con evidencia real, no sólo mockeada.

---

### Addendum 29/10/2026 — el mismo error, en el servidor de la UCC

En la evaluación del despliegue en `<IP-SERVIDOR>` (A1 del
[plan de mejoras post-despliegue](../Plan%20de%20mejoras%20post-despliegue%20UCC%20y%20respuestas%20de%20Facundo.md))
el registro devolvía 500 con `SSLCertVerificationError` por hostname: el `.env` del servidor tenía
`SMTP_HOST=<HOST-RELAY-ALIAS>`, el nombre de la comunicación de IT, no el corregido por esta decisión. Es el bug 1
otra vez, ahora en un `.env` armado a mano en el servidor (defecto D-UCC-01).

Verificado desde adentro del contenedor del backend:

- Los dos nombres llevan al mismo relay, `<IP-RELAY>` desde la red interna (desde afuera, el 20/07/2026,
  `<IP-PUBLICA-RELAY-1>` y `<IP-PUBLICA-RELAY-2>`).
- El certificado es solo para `<HOST-RELAY>`.
- Con `<HOST-RELAY>`, la verificación estricta del certificado y la autenticación pasan.

**Corrección:** `SMTP_HOST=<HOST-RELAY>` en el `.env` del servidor y `docker compose up -d backend` (un
`restart` no relee el `env_file`). Para que no se repita: el runbook del despliegue
(`docs/calidad/despliegue-ucc.md` §2) fija el valor esperado, y el error de TLS ya no sale como 500 sin código
(D-UCC-02, `auth/router.py`). Cierra los pendientes de cortesía con IT de esta decisión: la inconsistencia de su
documentación se le informa en el mismo pedido de la DECISIÓN 083.

**Verificación de punta a punta en el servidor (registro → mail → verificación → login):** hecha el 30/10/2026 desde un equipo de la red de la UCC, con `SMTP_HOST=<HOST-RELAY>`: el mail llegó y el login entró.

