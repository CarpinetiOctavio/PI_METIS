# nginx/ucc-local/: configuración de nginx propia del servidor de la UCC

Esta carpeta guarda la configuración de nginx que depende del servidor de la UCC y que no se publica porque el
repo es público. Lo único versionado es este README; los `*.conf` están en `.gitignore`.

`docker-compose.ucc-tls.yml` la monta de solo lectura en `/etc/nginx/ucc-local`, y `nginx/nginx.ucc.conf` incluye
todos sus `*.conf` (DECISIÓN 083). Solo se usa en ese servidor: el desarrollo, la demo y el CI no la montan.

## `real-ip.conf`

Una sola línea, con la IP desde la que entra el proxy externo (la da IT):

```nginx
set_real_ip_from <IP-PROXY>;
```

Con ella, nginx toma la IP real del cliente de la cabecera `X-Real-IP`, pero solo cuando el pedido llega del
proxy, porque cualquiera en la red podría falsificar esa cabecera.

**Si el archivo falta, nginx arranca igual y sin ningún error** (`nginx -t` da bien). Pero todo lo que llega por
el proxy queda registrado con la IP del proxy: el log no distingue a un usuario de otro, y un límite de pedidos
por origen los bloquearía a todos juntos.

Para crearlo, en el directorio del compose del servidor, con la IP real en lugar del marcador:

```bash
mkdir -p nginx/ucc-local
printf 'set_real_ip_from %s;\n' '<IP-PROXY>' > nginx/ucc-local/real-ip.conf
docker compose up -d --force-recreate nginx
```

Para verificar que se cargó, el conteo tiene que dar 1:

```bash
docker compose exec -T nginx nginx -T 2>/dev/null | grep -c '^set_real_ip_from'
```

Si después de recrearlo nginx no queda arriba (`docker compose ps nginx`), mirar `docker compose logs nginx`: una IP mal escrita o el marcador sin reemplazar en este archivo frenan a nginx y dejan a METIS sin el 80 ni el 4443. Corregir el archivo y volver a recrear nginx.

Runbook completo: `docs/calidad/despliegue-ucc.md`.
