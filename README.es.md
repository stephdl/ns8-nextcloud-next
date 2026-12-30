# ns8-nextcloud-next

[English](README.md) · [Français](README.fr.md) · **Español** · [Italiano](README.it.md) · [Deutsch](README.de.md)

Un módulo [Nextcloud](https://nextcloud.com) para [NethServer 8](https://github.com/NethServer/ns8-core),
basado en la última versión de Nextcloud y en la rama estable de sus dependencias.
Es un fork de [ns8-nextcloud](https://github.com/NethServer/ns8-nextcloud) creado para probar
pronto las nuevas versiones.

No hay migración desde ns8-nextcloud. Instálelo como un módulo nuevo, junto al antiguo si es
necesario.

| Componente | Versión |
| --- | --- |
| Nextcloud | 35, imagen oficial `fpm-alpine`, PHP 8.5 |
| MariaDB | 12.3 LTS |
| Redis | 8 |
| nginx | 1.30 estable |
| notify_push | 1.5.1 |

```mermaid
flowchart LR
    B["Browser, desktop<br/>and mobile clients"] -- "https://host/" --> T["Traefik :443"]
    subgraph NS8["NS8 node"]
        T --> N["nginx"]
        subgraph Pod["rootless pod nextcloud"]
            N --> A["nextcloud-app<br/>PHP-FPM + cron"]
            N -- "/push/" --> P["notify_push"]
            A --- D[("MariaDB")]
            A --- R[("Redis")]
            P --- D
            P --- R
        end
        A -- "LDAP" --> L["ldapproxy<br/>user domain"]
    end
```

## Documentación

- [Guía del administrador](docs/es/admin-guide.md): instalación, configuración, dominio de
  usuarios, correo, Collabora, autenticación de dos factores, copia de seguridad y
  restauración, resolución de problemas.
- [Guía del usuario](docs/es/user-guide.md): para la persona que usa Nextcloud. Iniciar sesión,
  conectar los clientes de escritorio y móviles, configurar la autenticación de dos factores.
- [Arquitectura](docs/es/architecture.md): contenedores, unidades de systemd, estado del módulo,
  acciones y lo que escribe cada una.

## Inicio rápido

```sh
add-module ghcr.io/stephdl/nextcloud-next:latest 1
```

La salida del comando devuelve el nombre de la instancia, por ejemplo `nextcloud-next1`.
Después, rellene la página Ajustes, o bien:

```sh
api-cli run module/nextcloud-next1/configure-module --data '{"host": "cloud.example.org", "lets_encrypt": false, "domain": "ad.example.org", "password": "Admin-pass-2026", "internal_smarthost": false}'
```

`host` e `internal_smarthost` son obligatorios. Deje `domain` vacío para usar solo cuentas
locales de Nextcloud. Let's Encrypt necesita un nombre DNS público para `host` que apunte al
nodo: ponga `lets_encrypt` a `true` solo en ese caso.

`password` es la contraseña de la cuenta `admin` de Nextcloud. Solo se usa en el primer
arranque, cuando Nextcloud se instala. Cambiarla más tarde en Ajustes no cambia la cuenta.
Consulte [Contraseña de admin](docs/es/admin-guide.md#contraseña-de-admin).

Abra `https://cloud.example.org` e inicie sesión como `admin`, o con una cuenta del dominio de
usuarios.

## Limitaciones conocidas

- No hay ruta de actualización desde ns8-nextcloud, y todavía no hay ninguna versión estable de
  este fork. Cada futura versión mayor de Nextcloud se debe instalar en orden: 35 y después 36.
  No se salte ninguna.
- `zzz_nethserver.conf` y `nginx.conf` se vuelven a escribir en cada actualización del módulo.
  Los cambios manuales en ellos se pierden.
- Quitar el dominio de usuarios en Ajustes no elimina la configuración LDAP de Nextcloud.
  Consulte [Cambiar el dominio de usuarios](docs/es/admin-guide.md#cambiar-el-dominio-de-usuarios).
- La contraseña de MariaDB es el mismo valor fijo en todas las instancias. La base de datos
  solo escucha dentro del pod, pero quien lea el estado del módulo también la lee.

## Pruebas

Las pruebas de Robot Framework de [tests/](tests/) se ejecutan en la CI en un nodo NS8 nuevo,
en Rocky Linux 9 y Debian 13. Instalan el módulo, lo configuran, comprueban que Nextcloud
responde, crean un usuario, suben un archivo con WebDAV y lo vuelven a leer, comprueban que
Nextcloud 35 y MariaDB 12.3 están en ejecución, y activan y desactivan las aplicaciones
externas. Una segunda batería instala una aplicación externa, hace una copia de seguridad del
módulo en el repositorio local del nodo, lo restaura en el mismo sitio, y comprueba los
archivos y el daemon HaRP de la nueva instancia. La última batería elimina el módulo.

El escenario de actualización activa la forja de stephdl, instala la versión publicada allí, la
actualiza a la imagen que se prueba, y comprueba que la configuración, u1 y su archivo se
conservan. La CI solo ejecuta el escenario de instalación hasta que nextcloud-next se publique
en la forja. Entonces, añada `update` a `scenarios` en
[test-module.yml](.github/workflows/test-module.yml).

Para ejecutar las pruebas en su propio nodo, consulte
[Running tests locally](https://github.com/NethServer/ns8-github-actions/blob/v1/README.md#running-tests-locally)
(en inglés).

## Traducciones

La interfaz está traducida al inglés, francés, italiano, alemán, español, portugués, portugués
de Brasil, euskera, neerlandés, árabe, tamil y ucraniano, en
`ui/public/i18n/<lang>/translation.json`. Este README y las páginas de `docs/` están traducidos
al francés, español, italiano y alemán, en `README.<lang>.md` y `docs/<lang>/`.
