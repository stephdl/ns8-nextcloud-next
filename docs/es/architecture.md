# Arquitectura

[English](../architecture.md) · [Français](../fr/architecture.md) · **Español** · [Italiano](../it/architecture.md) · [Deutsch](../de/architecture.md)

Cómo funciona ns8-nextcloud-next por dentro. Para el uso diario del módulo, consulte la
[guía del administrador](admin-guide.md).

## Red

```mermaid
flowchart LR
    C["Browser, clients"] -- "HTTPS :443" --> T["Traefik"]
    T -- "http://127.0.0.1:TCP_PORT" --> N
    subgraph Pod["pod nextcloud, slirp4netns"]
        N["nginx :80"] -- "FastCGI :9000" --> A["nextcloud-app"]
        N -- "/push/ :7867" --> P["notify_push"]
        A --> D[("MariaDB :3306")]
        A --> R[("Redis :6379")]
        P --> D
        P --> R
        N -- "/exapps/ :8780" --> H["nextcloud-harp"]
    end
    A -- "accountprovider = 10.0.2.2" --> L["ldapproxy"]
    A -- "SMTP" --> S["cluster smarthost"]
    H -- "podman socket" --> K["nextcloud-podman-api"]
    K -- "creates" --> E["ExApp containers, host network"]
    E -- "FRP tunnel 127.0.0.1:HARP_FRP_PORT" --> H
```

El módulo es rootless. Todos los contenedores comparten un pod, así que hablan entre sí por
`127.0.0.1`. El pod publica solo nginx, en `127.0.0.1:${TCP_PORT}`, el puerto que NS8 asigna al
módulo. Traefik dirige `host` hacia él, con redirección de HTTP a HTTPS.

El pod usa `slirp4netns:allow_host_loopback=true`. Dentro del pod, `10.0.2.2` es el loopback
del nodo. Nextcloud llega ahí a ldapproxy.

El módulo pide a NS8 un segundo puerto, `HARP_FRP_PORT`. El pod publica el puerto FRP de HaRP
en `127.0.0.1:${HARP_FRP_PORT}`. Consulte [Aplicaciones externas](#aplicaciones-externas).

## Componentes

| Contenedor | Imagen | Función |
| --- | --- | --- |
| `nextcloud-app` | `ghcr.io/stephdl/nextcloud-next-app`, a partir de `nextcloud:35-fpm-alpine` | PHP-FPM y cron, bajo supervisord |
| `nextcloud-nginx` | `nginx:1.30-alpine` | servidor web, archivos estáticos, proxy de `/push/` |
| `nextcloud-db` | `mariadb:12.3` | base de datos |
| `nextcloud-redis` | `redis:8-alpine` | bloqueo de archivos y caché, archivo de solo anexado |
| `nextcloud-notify_push` | `ghcr.io/stephdl/nextcloud-next-notify_push`, compilado desde el código fuente | notificaciones push a los clientes |
| `nextcloud-harp` | `ghcr.io/nextcloud/nextcloud-appapi-harp` | daemon de despliegue y proxy de las aplicaciones externas, solo cuando `exapps` está activado |

La imagen de la aplicación añade a la oficial:

- ffmpeg, ImageMagick y el cliente samba, para las vistas previas y el almacenamiento externo
  SMB
- las extensiones de PHP `bz2`, `imap` y `smbclient`
- [ns.config.php](../../nextcloud/ns.config.php): actualizador web desactivado, comprobador de
  actualizaciones desactivado, registros a stderr, ventana de mantenimiento a la 1:00 UTC,
  nginx como proxy de confianza
- cron mediante `crond` de busybox, cada 5 minutos

La imagen de notify_push compila como binario estático la versión definida en
[notify_push/Dockerfile](../../notify_push/Dockerfile).

### Volúmenes

| Volumen | Contenido |
| --- | --- |
| `nextcloud-app-data` | `/var/www/html`: código, `config.php`, aplicaciones, archivos de los usuarios |
| `nextcloud-db-data` | datos de MariaDB |
| `nextcloud-redis-data` | archivo de solo anexado de Redis |

nginx monta los volúmenes de `nextcloud-app` para servir los archivos estáticos.

### Unidades de systemd

| Unidad | Función |
| --- | --- |
| `nextcloud.service` | crea el pod. Las demás unidades están ligadas a él. |
| `nextcloud-db.service` | MariaDB. Espera hasta que `mariadb-admin ping` responda. |
| `nextcloud-redis.service` | Redis. Espera hasta que `redis-cli PING` responda. |
| `nextcloud-app.service` | Nextcloud. Arranca después de la base de datos y de Redis. |
| `nextcloud-nginx.service` | nginx |
| `nextcloud-notify_push.service` | notify_push. `setup-notify_push` escribe su entorno antes del arranque. |
| `nextcloud-podman-api.service` | API rootless de podman en `%t/nextcloud-podman.sock`. Solo cuando `exapps` está activado. |
| `nextcloud-harp.service` | HaRP, en el pod. `PartOf=nextcloud.service`, así que un reinicio del pod lo reinicia. Solo cuando `exapps` está activado. |

`nextcloud-app.service` hace más que ejecutar el contenedor:

1. Antes del arranque, `discover-smarthost` escribe `smarthost.env` a partir del smarthost del
   clúster.
2. Después del arranque, `wait-startup` consulta `occ status` hasta que Nextcloud está
   instalado, 60 intentos.
3. `setup-smtp` escribe o elimina los ajustes de correo en Nextcloud.
4. `setup-ldap` vincula el dominio de usuarios y escribe los ajustes LDAP.

Así, un reinicio de `nextcloud-app` vuelve a aplicar el smarthost y el dominio de usuarios.

## Estado del módulo

| Archivo | Lo escribe | Contenido |
| --- | --- | --- |
| `config.json` | `configure-module` | la entrada del último `configure-module` |
| `config.env` | `configure-module` | entorno de `nextcloud-app`: host, cuenta admin, base de datos, Redis, Collabora |
| `database.env` | `configure-module` | entorno de MariaDB, con `MARIADB_AUTO_UPGRADE=true` |
| `smarthost.env` | `discover-smarthost` | ajustes SMTP, vacío cuando `internal_smarthost` es true |
| `notify_push.env` | `setup-notify_push` | URL de la base de datos y de Redis de notify_push |
| `nginx.conf` | `create-module`, cada actualización | configuración de nginx |
| `zzz_nethserver.conf` | `create-module`, cada actualización | pool de PHP-FPM |
| `harp.env` | `setup-harp` | clave compartida de HaRP y AppAPI, modo 600 |
| `environment` | core de NS8, `setup-harp` | URL de las imágenes, `TCP_PORT`, `HARP_FRP_PORT`, y `LDAP_MAIL_ATTRIBUTE` cuando está definida |

Las contraseñas de la base de datos y de Redis están fijadas en
[20configure](../../imageroot/actions/configure-module/20configure). Ninguno de los dos servicios
escucha fuera del pod.

## Secuencia de instalación

`configure-module` ejecuta estos pasos:

| Paso | Hace |
| --- | --- |
| `15traefik` | define la ruta para `host`, con redirección de HTTP a HTTPS y Let's Encrypt cuando se pide |
| `20configure` | escribe `config.env`, `database.env`, `config.json` |
| `50systemd` | activa y reinicia todas las unidades |
| `80configure_collabora` | instala y configura `richdocuments` cuando `collabora_host` está definido |
| `85exapps` | inicia o detiene HaRP, registra el daemon `harp_proxy`. Consulte [Aplicaciones externas](#aplicaciones-externas). |
| `90apps_management` | desactiva `logreader`, instala notify_push y define su endpoint en `https://host/push` |

En el primer arranque, el entrypoint oficial instala Nextcloud con `NEXTCLOUD_ADMIN_USER` y
`NEXTCLOUD_ADMIN_PASSWORD`. Los arranques posteriores ejecutan `occ upgrade` cuando la imagen
contiene un Nextcloud más reciente. Nextcloud ignora estas dos variables una vez instalado.

## Copia de seguridad y restauración

La copia de seguridad contiene `volumes/nextcloud-app-data`, `state/restore/dump.sql`,
`state/config.json` y `state/harp.env`
([state-include.conf](../../imageroot/etc/state-include.conf)). `module-dump-state` escribe el
volcado con `mariadb-dump --all-databases` cuando MariaDB está en ejecución.
`module-cleanup-state` lo elimina después de la copia.

`nextcloud-db.service` monta `state/restore/` en `/docker-entrypoint-initdb.d/`. MariaDB
ejecuta los archivos que hay ahí solo cuando su volumen de datos está vacío, es decir, en una
instancia nueva o restaurada. `restore-module` ejecuta entonces `configure-module` con el
`config.json` guardado, sin `lets_encrypt`. `clone-module` hace lo mismo.

`state/environment` nunca se restaura: NS8 lo vuelve a generar. Una variable añadida a mano,
como `LDAP_MAIL_ATTRIBUTE`, se pierde.

## Actualización

`update-module.d` se ejecuta después de que el core haya descargado las nuevas imágenes:

| Paso | Hace |
| --- | --- |
| `10expand_config` | vuelve a escribir `nginx.conf` y `zzz_nethserver.conf` |
| `15update_settings` | define `trusted_proxies` y `maintenance_window_start`, desactiva `logreader` |
| `17smarthost_switch` | añade `internal_smarthost` a las configuraciones antiguas |
| `20restart` | reinicia todas las unidades activas y después espera al bloqueo de actualización de Nextcloud |
| `50bind_user_domain` | vincula el dominio de usuarios cuando el core no lo registró |

## Eventos

| Evento | Gestor |
| --- | --- |
| `smarthost-changed` | reinicia `nextcloud-app`, que escribe los nuevos ajustes de correo |
| `user-domain-changed` | reinicia el módulo cuando el dominio modificado es el suyo |

## Acciones

| Acción | Propósito |
| --- | --- |
| `create-module` | ejecuta `setup-harp`, escribe `nginx.conf` y `zzz_nethserver.conf` |
| `configure-module` | consulte [Secuencia de instalación](#secuencia-de-instalación) |
| `get-configuration` | `config.json` más `lets_encrypt` de la ruta, estado de instalación y de ejecución, y las instancias de Collabora del clúster |
| `get-facts` | número de usuarios totales y de usuarios activos |
| `restore-module` | ejecuta `configure-module` con los ajustes restaurados |
| `clone-module` | igual que `restore-module` |

Todos los campos de configuración están en
[configure-module/validate-input.json](../../imageroot/actions/configure-module/validate-input.json).

## Aplicaciones externas

AppAPI despliega las aplicaciones externas a través de HaRP. Cuando `exapps` está activado,
`85exapps` activa `nextcloud-podman-api.service` y `nextcloud-harp.service`, y después registra
HaRP:

```sh
occ app_api:daemon:register harp_proxy HaRP docker-install http localhost:8780 \
    http://127.0.0.1:${TCP_PORT} --net host --harp \
    --harp_frp_address 127.0.0.1:${HARP_FRP_PORT} --harp_shared_key <key> --set-default
```

HaRP se ejecuta en el pod, así que nginx y Nextcloud llegan a él en `localhost:8780`. Crea los
contenedores de las ExApps a través del socket de podman, fuera del pod. Usan la red del host.
Cada ExApp abre un túnel FRP hacia `127.0.0.1:${HARP_FRP_PORT}`, y HaRP envía por él las
peticiones de Nextcloud. Dos instancias en el mismo nodo no entran en conflicto: cada ExApp
escucha en el loopback de su propio túnel.

Las ExApps llaman a Nextcloud en `http://127.0.0.1:${TCP_PORT}`. nginx escucha en este puerto
también dentro del pod, así que la misma URL funciona desde el pod y desde el host, sin el
certificado público. `85exapps` añade `127.0.0.1` a `trusted_domains`.

Opciones que no funcionaron:

- `--net container:<pod infra>`: HaRP solo acepta `host`, `bridge` o un nombre de red.
- Una red de podman dedicada: con pasta, sus contenedores no pueden alcanzar el loopback del
  nodo.
- La URL pública como `nextcloud_url`: falla con un certificado autofirmado.

Podman rootless no inicia los contenedores `unless-stopped` después de un reinicio del
servidor. `nextcloud-harp.service` inicia los contenedores `nc_app_*` después de HaRP, excepto
los que tienen `StoppedByUser=true`: AppAPI los detuvo porque el administrador desactivó la
ExApp.

Desactivar la función detiene las ExApps en ejecución con `podman stop`, que además define
`StoppedByUser`. `85exapps` escribe sus ID en `state/exapps-running` y las vuelve a iniciar
cuando se activa de nuevo la función.

`85exapps` espera al `nextcloud-init-sync.lock` del entrypoint antes de llamar a `occ`. Cuando
los puertos del daemon registrado difieren de los actuales, escribe las ExApps registradas y su
estado en `state/exapps-reinstall`, las elimina con `--force`, y después anula el registro del
daemon y lo vuelve a registrar. Esto ocurre después de cada restauración: la nueva instancia
recibe nuevos puertos, y los contenedores de las ExApps no están en la copia de seguridad, así
que las ExApps de la base de datos restaurada no pueden ejecutarse de todos modos.

Después, `85exapps` inicia la unidad transitoria `nextcloud-exapps-reinstall`, que ejecuta
`reinstall-exapps` en segundo plano. Vuelve a instalar cada ExApp desde la tienda de
aplicaciones, desactiva las que estaban desactivadas, y conserva en `exapps-reinstall` solo las
que han fallado. La restauración no espera a la descarga de las imágenes.

## Comandos auxiliares

Ejecútelos con `runagent -m nextcloud-next1 <command>`.

| Comando | Propósito |
| --- | --- |
| `occ` | ejecuta `occ` como `www-data` en `nextcloud-app` |
| `nextcloud-db-optimize` | correcciones lentas de la base de datos que indica `occ setupchecks` |
| `setup-ldap`, `setup-smtp`, `discover-smarthost`, `setup-notify_push`, `wait-startup` | los llaman las unidades, no se ejecutan a mano |
| `setup-harp` | lo llama `create-module`, no se ejecuta a mano |
| `reinstall-exapps` | lo inicia `85exapps` después de una restauración, no se ejecuta a mano |

`configure-module/30traefik` y `destroy-module/30traefik` son marcadores de posición vacíos.
Ocultan archivos de imágenes antiguas. Consulte NethServer/dev#7058.
