# Guía del administrador

[English](../admin-guide.md) · [Français](../fr/admin-guide.md) · **Español** · [Italiano](../it/admin-guide.md) · [Deutsch](../de/admin-guide.md)

Esta guía es para el administrador de NS8 que gestiona el módulo. La persona que usa Nextcloud
tiene su propia [guía del usuario](user-guide.md). El funcionamiento interno del módulo se
explica en [arquitectura](architecture.md).

Los ejemplos usan la instancia `nextcloud-next1`.

## Instalación

```sh
add-module ghcr.io/stephdl/nextcloud-next:latest 1
```

La salida del comando devuelve el nombre de la instancia:

```text
{'module_id': 'nextcloud-next1', 'image_name': 'nextcloud-next', 'image_url': 'ghcr.io/stephdl/nextcloud-next:latest'}
```

El módulo no arranca hasta que se configura.

## Página Estado

La página Estado del módulo muestra el nombre de host con un enlace a Nextcloud, el nodo, la
copia de seguridad, los registros del sistema, los servicios con fallos, las imágenes y los
volúmenes. **Reiniciar la aplicación** reinicia todos los contenedores del módulo. Nextcloud no
está disponible durante unos segundos.

## Configuración

Rellene la página Ajustes, o ejecute `configure-module`:

```sh
api-cli run module/nextcloud-next1/configure-module --data - <<EOF
{
    "host": "cloud.example.org",
    "lets_encrypt": true,
    "domain": "ad.example.org",
    "password": "Admin-pass-2026",
    "internal_smarthost": false
}
EOF
```

La primera ejecución instala Nextcloud y tarda unos minutos.

### Campos

| Campo | Obligatorio | Significado |
| --- | --- | --- |
| `host` | sí | Nombre de host de Nextcloud. Traefik lo dirige al módulo, y es el único dominio de confianza. |
| `internal_smarthost` | sí | `false`: los ajustes del smarthost del clúster se aplican en cada arranque. `true`: el correo se configura en el panel de administración de Nextcloud. Consulte [Correo](#correo). |
| `lets_encrypt` | no | Solicitar un certificado Let's Encrypt para `host`. Necesita un nombre DNS público que apunte al nodo. |
| `domain` | no | Dominio de usuarios del clúster. Vacío significa solo cuentas locales de Nextcloud. |
| `password` | no | Contraseña de la cuenta `admin`. Se usa solo en la primera instalación. Predeterminada `Nethesis,1234`. |
| `collabora_host` | no | Nombre de host de una instancia de Collabora. Consulte [Collabora Online](#collabora-online). |
| `tls_verify_collabora` | no | Verificar el certificado de Collabora. |
| `exapps` | no | Ejecutar el daemon de despliegue de las aplicaciones externas. Predeterminado `false`. Consulte [Aplicaciones externas](#aplicaciones-externas). |

Cada ejecución de `configure-module` reinicia todos los contenedores del módulo. Los usuarios
pierden su sesión durante aproximadamente un minuto.

### Contraseña de admin

Nextcloud solo lee `password` cuando se instala, en el primer arranque. Después, cambiar el
campo no cambia la cuenta `admin`. Cámbiela en Nextcloud, o bien:

```sh
runagent -m nextcloud-next1 occ user:resetpassword admin
```

## Dominio de usuarios

Defina `domain` con un dominio de usuarios del clúster, interno o externo, OpenLDAP o Active
Directory. Nextcloud lee entonces sus usuarios y grupos a través de ldapproxy. Los ajustes
LDAP se vuelven a escribir en cada arranque de `nextcloud-app`, así que un cambio hecho en la
página LDAP de Nextcloud no se mantiene.

Los usuarios inician sesión con:

- OpenLDAP: `uid` o `mail`.
- Active Directory: `sAMAccountName` (`john`) o `userPrincipalName` (`john@ad.example.org`).

### Dirección de correo de los usuarios de AD

Con Active Directory, Nextcloud toma de forma predeterminada la dirección de correo de un
usuario de `userPrincipalName`. Ese es el nombre de inicio de sesión de AD, no siempre la
dirección de correo real. Para leer el atributo `mail` en su lugar, y permitir que los
usuarios inicien sesión también con él:

```sh
runagent -m nextcloud-next1 python3 -c "import agent; agent.set_env('LDAP_MAIL_ATTRIBUTE', 'mail')"
runagent -m nextcloud-next1 systemctl --user restart nextcloud-app
```

Esta variable no tiene efecto con OpenLDAP, que siempre usa `mail`. Una restauración no la
conserva: vuelva a definirla en la instancia restaurada.

### Buscar el ID de un usuario

Los usuarios LDAP tienen un ID interno de Nextcloud, un UUID, no su nombre de inicio de
sesión:

```sh
runagent -m nextcloud-next1 occ user:list
```

```text
  - admin: admin
  - 0A1B2C3D-0000-4000-8000-000000000001: John Doe (john.doe)
```

Use ese ID en todos los comandos `occ` sobre un usuario.

### Cambiar el dominio de usuarios

Defina el nuevo dominio en Ajustes. El módulo lo vincula y escribe los nuevos ajustes LDAP.
Vaciar el campo no elimina la antigua configuración LDAP de Nextcloud. Para dejar de usar
LDAP:

```sh
runagent -m nextcloud-next1 occ ldap:set-config s01 ldapConfigurationActive 0
```

## Correo

Con `internal_smarthost` a `false`, el módulo copia los ajustes del smarthost del clúster a
Nextcloud en cada arranque de `nextcloud-app`, y de nuevo cuando cambia el smarthost. El correo
sale como `no-reply@<domain of host>`. Se acepta un certificado autofirmado del smarthost
cuando el smarthost está configurado para omitir la comprobación TLS.

Con `false` y sin smarthost del clúster, el módulo elimina los ajustes SMTP introducidos en el
panel de administración de Nextcloud.

Con `true`, el módulo no toca los ajustes de correo. Defínalos en
**Configuraciones de administración > Ajustes básicos**.

## Collabora Online

Instale primero el módulo Collabora en el clúster. Después, elíjalo en Ajustes, o defina
`collabora_host` con su nombre de host. El módulo instala y activa la aplicación
**Nextcloud Office** (`richdocuments`) y la apunta a `https://<collabora_host>`. Deje
`tls_verify_collabora` desactivado solo cuando Collabora tenga un certificado autofirmado.

Vaciar el campo no desactiva la aplicación. Desactívela en Nextcloud si es necesario.

## Aplicaciones externas

Las aplicaciones externas (ExApps) son aplicaciones de Nextcloud distribuidas como
contenedores, en su mayoría en Python. La mayor parte ejecutan IA en el servidor, sin enviar
datos a un servicio externo. Ejemplos: Local Machine Translation (`translate2`),
Speech-To-Text (`stt_whisper2`), el modelo local de Nextcloud Assistant (`llm2`).

Active **Aplicaciones externas** en Ajustes, o ponga `exapps` a `true`. El módulo inicia
entonces HaRP, el proxy de AppAPI, y lo registra como el daemon de despliegue predeterminado
`harp_proxy`. Instale las ExApps desde la tienda de aplicaciones de Nextcloud, en
**Apps Externas**, como cualquier otra aplicación.

Cosas que debe saber antes de activarlo:

- Las imágenes son grandes. `translate2` ocupa unos 3 GB. Residen en el directorio personal
  del usuario del módulo, en el disco del nodo.
- Las ExApps se ejecutan en la CPU. No hay acceso a la GPU. La traducción funciona bien. Un
  modelo de lenguaje local responde en minutos.
- Las ExApps y sus datos no están en la copia de seguridad. Después de una restauración, el
  módulo las vuelve a instalar desde la tienda de aplicaciones en segundo plano, con su estado
  activado o desactivado. Sus datos empiezan vacíos. Una ExApp que no esté en la tienda de
  aplicaciones, o un nodo sin internet, necesita una instalación manual. Siga el proceso con
  `runagent -m nextcloud-next1 journalctl --user -u nextcloud-exapps-reinstall`.
- HaRP controla los contenedores del usuario del módulo mediante la API de podman. Se ejecuta
  sin aislamiento SELinux en Rocky Linux, porque de lo contrario SELinux bloquea el socket.

Desactivar la función detiene HaRP y las ExApps. Sus contenedores y datos permanecen, así que
al volver a activarla se recuperan. Para eliminar definitivamente una ExApp, elimínela primero
en Nextcloud.

Después de un reinicio del servidor o del módulo, las ExApps vuelven a arrancar, excepto las
desactivadas en Nextcloud.

## Autenticación de dos factores

Consulte la [documentación de Nextcloud](https://docs.nextcloud.com/server/stable/admin_manual/configuration_user/two_factor-auth.html)
para conocer todas las opciones. La aplicación TOTP forma parte de Nextcloud. Los usuarios la
configuran ellos mismos. Consulte la
[guía del usuario](user-guide.md#autenticación-de-dos-factores).

Imponerla a todos los usuarios:

```sh
runagent -m nextcloud-next1 occ twofactorauth:enforce --on
```

Los usuarios sin segundo factor deben configurarlo en su siguiente inicio de sesión. Para
limitarlo a algunos grupos, añada `--group <group>` o `--exclude <group>`. Compruebe la
política con `occ twofactorauth:enforce` y deje de imponerla con
`occ twofactorauth:enforce --off`.

### Un usuario ha perdido la aplicación de autenticación

```sh
runagent -m nextcloud-next1 occ twofactorauth:disable 0A1B2C3D-0000-4000-8000-000000000001 totp
```

Esto elimina el secreto TOTP, así que la entrada antigua de la aplicación deja de funcionar.
En el siguiente inicio de sesión, el usuario vuelve a configurar TOTP con un nuevo código QR:
de inmediato cuando TOTP es obligatorio, o si no en **Ajustes personales > Seguridad**. Los
códigos de respaldo no cuentan como segundo factor y no evitan este paso.

Compruebe el resultado:

```sh
runagent -m nextcloud-next1 occ twofactorauth:state 0A1B2C3D-0000-4000-8000-000000000001
```

No ejecute `occ twofactorauth:cleanup totp`: elimina TOTP para todos los usuarios.

## Ejecutar occ

```sh
runagent -m nextcloud-next1 occ <args>
```

Ejemplos: `occ status`, `occ setupchecks`, `occ app:list`, `occ user:list`.

## Ajustar PHP-FPM

Los ajustes del pool de FPM están en `zzz_nethserver.conf`, en el estado del módulo:

```sh
runagent -m nextcloud-next1 vi zzz_nethserver.conf
runagent -m nextcloud-next1 systemctl --user restart nextcloud-app
```

El valor predeterminado es `pm.max_children = 50`. Una actualización del módulo y una
restauración vuelven a escribir el archivo con los valores predeterminados. Anote sus cambios.

PHP tiene un límite de memoria de 1024M. nginx limita las subidas a 10G.

## Mantenimiento de la base de datos

Algunas correcciones de la base de datos que pide Nextcloud son demasiado lentas para
ejecutarse durante una actualización. Ejecútelas fuera del horario de oficina:

```sh
runagent -m nextcloud-next1 nextcloud-db-optimize
```

El script lee `occ setupchecks` y ejecuta solo las correcciones que este indica: el formato de
fila de las tablas, las migraciones de tipos MIME pendientes y los índices que faltan.

## Copia de seguridad y restauración

La copia de seguridad del clúster contiene el volumen `nextcloud-app-data`, con los archivos de
todos los usuarios, el código de Nextcloud y `config.php`. También contiene un volcado de la
base de datos, hecho con `mariadb-dump` al inicio de la copia, y los ajustes del módulo. Redis
no se guarda: solo contiene cachés y bloqueos.

Los usuarios pueden seguir trabajando durante la copia. Un archivo subido mientras se ejecuta
la copia puede estar en el volumen pero no en el volcado, o al revés. Ejecute la copia por la
noche.

### Restauración

La restauración crea una nueva instancia, por ejemplo `nextcloud-next2`, en el nodo que usted
elija. MariaDB carga el volcado en su primer arranque y después el módulo ejecuta
`configure-module` con los ajustes guardados. Let's Encrypt se desactiva en la instancia
restaurada. Vuelva a activarlo en Ajustes cuando el nombre de host apunte al nodo.

La instancia restaurada conserva el mismo nombre de host. Cuando la instancia antigua sigue en
ejecución, las dos responden al mismo nombre y Traefik elige una. Elimine la instancia antigua,
o dé otro nombre de host a la nueva.

No se restauran: `LDAP_MAIL_ATTRIBUTE`, los cambios en `zzz_nethserver.conf` ni las
aplicaciones externas. Vuelva a configurarlos.

### Clonación y traslado

La clonación copia los volúmenes a una nueva instancia con los mismos ajustes. Tiene el mismo
problema de dos instancias con un solo nombre de host. El traslado lo conserva todo y elimina
el origen.

## Actualización

```sh
update-module nextcloud-next1
```

La actualización reinicia los contenedores. En su primer arranque, la nueva imagen de
`nextcloud-app` ejecuta por sí misma la actualización de Nextcloud, y MariaDB actualiza sus
tablas del sistema. Los usuarios ven una página de mantenimiento hasta que termina.

Nextcloud no puede saltarse una versión mayor. Actualice las versiones mayores de una en una.

## Desinstalación

```sh
remove-module --no-preserve nextcloud-next1
```

Esto elimina los volúmenes, es decir, todos los archivos y la base de datos.

## Resolución de problemas

**Nextcloud dice "Acceso a través de un dominio del que no se confía".** El navegador ha usado
un nombre distinto de `host`. Use `host`, o cámbielo en Ajustes.

**Las comprobaciones de configuración dicen que la última tarea en segundo plano se ejecutó
hace 56 años.** La instancia es nueva. Cron se ejecuta cada 5 minutos dentro de
`nextcloud-app`. Vuelva a mirar después.

**Los usuarios LDAP no pueden iniciar sesión.** Compruebe el dominio de usuarios en el clúster
y después:

```sh
runagent -m nextcloud-next1 occ ldap:test-config s01
```

**Un servicio está caído.**

```sh
runagent -m nextcloud-next1 systemctl --user --failed
runagent -m nextcloud-next1 podman logs --tail 50 nextcloud-app
```

Cada contenedor escribe en el diario con su propio nombre: `nextcloud-app`, `nextcloud-db`,
`nextcloud-redis`, `nextcloud-nginx`, `nextcloud-notify_push`. Los registros de todas las
instancias del nodo usan los mismos nombres, así que filtre por hora o use `podman logs` como
arriba.
