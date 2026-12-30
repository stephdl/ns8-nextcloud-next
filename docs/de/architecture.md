# Architektur

[English](../architecture.md) · [Français](../fr/architecture.md) · [Español](../es/architecture.md) · [Italiano](../it/architecture.md) · **Deutsch**

Wie ns8-nextcloud-next intern funktioniert. Zur täglichen Nutzung des Moduls siehe das
[Administrationshandbuch](admin-guide.md).

## Netzwerk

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

Das Modul ist rootless. Alle Container teilen sich einen Pod, sie kommunizieren daher über
`127.0.0.1`. Der Pod veröffentlicht nur nginx, auf `127.0.0.1:${TCP_PORT}`, dem Port, den NS8
dem Modul gibt. Traefik leitet `host` dorthin weiter, mit Umleitung von HTTP auf HTTPS.

Der Pod verwendet `slirp4netns:allow_host_loopback=true`. Im Pod ist `10.0.2.2` das Loopback
des Knotens. Nextcloud erreicht dort ldapproxy.

Das Modul fordert von NS8 einen zweiten Port an, `HARP_FRP_PORT`. Der Pod veröffentlicht den
FRP-Port von HaRP auf `127.0.0.1:${HARP_FRP_PORT}`, siehe [Externe Apps](#externe-apps).

## Komponenten

| Container | Image | Rolle |
| --- | --- | --- |
| `nextcloud-app` | `ghcr.io/stephdl/nextcloud-next-app`, aus `nextcloud:35-fpm-alpine` | PHP-FPM und cron, unter supervisord |
| `nextcloud-nginx` | `nginx:1.30-alpine` | Webserver, statische Dateien, Proxy für `/push/` |
| `nextcloud-db` | `mariadb:12.3` | Datenbank |
| `nextcloud-redis` | `redis:8-alpine` | Dateisperren und Cache, Append-only-Datei |
| `nextcloud-notify_push` | `ghcr.io/stephdl/nextcloud-next-notify_push`, aus dem Quellcode gebaut | Push-Benachrichtigungen an die Clients |
| `nextcloud-harp` | `ghcr.io/nextcloud/nextcloud-appapi-harp` | Deploy-Daemon und Proxy für Externe Apps, nur wenn `exapps` eingeschaltet ist |

Das App-Image ergänzt das offizielle um:

- ffmpeg, ImageMagick und den Samba-Client, für Vorschaubilder und externen SMB-Speicher
- die PHP-Erweiterungen `bz2`, `imap` und `smbclient`
- [ns.config.php](../../nextcloud/ns.config.php): Web-Updater aus, Update-Prüfung aus, Logs nach
  stderr, Wartungsfenster um 1:00 UTC, nginx als vertrauenswürdiger Proxy
- cron über `crond` von busybox, alle 5 Minuten

Das notify_push-Image baut das in [notify_push/Dockerfile](../../notify_push/Dockerfile)
festgelegte Release als statisches Binary.

### Volumes

| Volume | Inhalt |
| --- | --- |
| `nextcloud-app-data` | `/var/www/html`: Code, `config.php`, Apps, Benutzerdateien |
| `nextcloud-db-data` | MariaDB-Daten |
| `nextcloud-redis-data` | Append-only-Datei von Redis |

nginx bindet die Volumes von `nextcloud-app` ein, um statische Dateien auszuliefern.

### Systemd-Units

| Unit | Rolle |
| --- | --- |
| `nextcloud.service` | erstellt den Pod. Die anderen Units sind an ihn gebunden. |
| `nextcloud-db.service` | MariaDB. Wartet, bis `mariadb-admin ping` antwortet. |
| `nextcloud-redis.service` | Redis. Wartet, bis `redis-cli PING` antwortet. |
| `nextcloud-app.service` | Nextcloud. Startet nach der Datenbank und Redis. |
| `nextcloud-nginx.service` | nginx |
| `nextcloud-notify_push.service` | notify_push. `setup-notify_push` schreibt vor dem Start seine Umgebung. |
| `nextcloud-podman-api.service` | rootless Podman-API auf `%t/nextcloud-podman.sock`. Nur wenn `exapps` eingeschaltet ist. |
| `nextcloud-harp.service` | HaRP, im Pod. `PartOf=nextcloud.service`, sodass ein Neustart des Pods es neu startet. Nur wenn `exapps` eingeschaltet ist. |

`nextcloud-app.service` tut mehr, als den Container auszuführen:

1. Vor dem Start schreibt `discover-smarthost` die Datei `smarthost.env` aus dem Smarthost des
   Clusters.
2. Nach dem Start fragt `wait-startup` so lange `occ status` ab, bis Nextcloud installiert ist,
   60 Versuche.
3. `setup-smtp` schreibt oder löscht die E-Mail-Einstellungen in Nextcloud.
4. `setup-ldap` bindet die Benutzerdomäne und schreibt die LDAP-Einstellungen.

Ein Neustart von `nextcloud-app` wendet daher den Smarthost und die Benutzerdomäne erneut an.

## State-Verzeichnis des Moduls

| Datei | Geschrieben von | Inhalt |
| --- | --- | --- |
| `config.json` | `configure-module` | die Eingabe des letzten `configure-module` |
| `config.env` | `configure-module` | Umgebung von `nextcloud-app`: Host, Admin-Konto, Datenbank, Redis, Collabora |
| `database.env` | `configure-module` | Umgebung von MariaDB, mit `MARIADB_AUTO_UPGRADE=true` |
| `smarthost.env` | `discover-smarthost` | SMTP-Einstellungen, leer, wenn `internal_smarthost` true ist |
| `notify_push.env` | `setup-notify_push` | Datenbank- und Redis-URLs von notify_push |
| `nginx.conf` | `create-module`, jedes Update | nginx-Konfiguration |
| `zzz_nethserver.conf` | `create-module`, jedes Update | PHP-FPM-Pool |
| `harp.env` | `setup-harp` | gemeinsamer Schlüssel von HaRP und AppAPI, Modus 600 |
| `environment` | NS8-Core, `setup-harp` | Image-URLs, `TCP_PORT`, `HARP_FRP_PORT` und `LDAP_MAIL_ATTRIBUTE`, wenn gesetzt |

Die Passwörter für die Datenbank und Redis sind fest in
[20configure](../../imageroot/actions/configure-module/20configure) hinterlegt. Keiner der beiden
Dienste lauscht außerhalb des Pods.

## Installationsablauf

`configure-module` führt diese Schritte aus:

| Schritt | Funktion |
| --- | --- |
| `15traefik` | setzt die Route für `host`, mit Umleitung von HTTP auf HTTPS und Let's Encrypt, wenn verlangt |
| `20configure` | schreibt `config.env`, `database.env`, `config.json` |
| `50systemd` | aktiviert alle Units und startet sie neu |
| `80configure_collabora` | installiert und konfiguriert `richdocuments`, wenn `collabora_host` gesetzt ist |
| `85exapps` | startet oder stoppt HaRP, registriert den Daemon `harp_proxy`. Siehe [Externe Apps](#externe-apps). |
| `90apps_management` | deaktiviert `logreader`, installiert notify_push und setzt seinen Endpunkt auf `https://host/push` |

Beim ersten Start installiert der offizielle Entrypoint Nextcloud mit `NEXTCLOUD_ADMIN_USER`
und `NEXTCLOUD_ADMIN_PASSWORD`. Spätere Starts führen `occ upgrade` aus, wenn das Image eine
neuere Nextcloud-Version enthält. Nach der Installation ignoriert Nextcloud diese beiden
Variablen.

## Sicherung und Wiederherstellung

Die Sicherung enthält `volumes/nextcloud-app-data`, `state/restore/dump.sql`,
`state/config.json` und `state/harp.env`
([state-include.conf](../../imageroot/etc/state-include.conf)). `module-dump-state` schreibt den
Dump mit `mariadb-dump --all-databases`, wenn MariaDB läuft. `module-cleanup-state` löscht ihn
nach der Sicherung.

`nextcloud-db.service` bindet `state/restore/` unter `/docker-entrypoint-initdb.d/` ein.
MariaDB führt die Dateien dort nur aus, wenn sein Datenvolume leer ist, also bei einer neuen
oder wiederhergestellten Instanz. `restore-module` führt danach `configure-module` mit der
gespeicherten `config.json` aus, ohne `lets_encrypt`. `clone-module` tut dasselbe.

`state/environment` wird nie wiederhergestellt: NS8 baut es neu auf. Eine von Hand
hinzugefügte Variable wie `LDAP_MAIL_ATTRIBUTE` geht verloren.

## Update

`update-module.d` läuft, nachdem der Core die neuen Images geladen hat:

| Schritt | Funktion |
| --- | --- |
| `10expand_config` | schreibt `nginx.conf` und `zzz_nethserver.conf` neu |
| `15update_settings` | setzt `trusted_proxies` und `maintenance_window_start`, deaktiviert `logreader` |
| `17smarthost_switch` | fügt alten Konfigurationen `internal_smarthost` hinzu |
| `20restart` | startet jede aktive Unit neu und wartet dann auf die Upgrade-Sperre von Nextcloud |
| `50bind_user_domain` | bindet die Benutzerdomäne, wenn der Core sie nicht vermerkt hat |

## Events

| Event | Handler |
| --- | --- |
| `smarthost-changed` | startet `nextcloud-app` neu, das die neuen E-Mail-Einstellungen schreibt |
| `user-domain-changed` | startet das Modul neu, wenn die geänderte Domäne seine eigene ist |

## Aktionen

| Aktion | Zweck |
| --- | --- |
| `create-module` | `setup-harp` ausführen, `nginx.conf` und `zzz_nethserver.conf` schreiben |
| `configure-module` | siehe [Installationsablauf](#installationsablauf) |
| `get-configuration` | `config.json` plus `lets_encrypt` aus der Route, Installations- und Laufzustand und die Collabora-Instanzen des Clusters |
| `get-facts` | Anzahl aller Benutzer und der aktiven Benutzer |
| `restore-module` | `configure-module` mit den wiederhergestellten Einstellungen ausführen |
| `clone-module` | wie `restore-module` |

Alle Konfigurationsfelder stehen in
[configure-module/validate-input.json](../../imageroot/actions/configure-module/validate-input.json).

## Externe Apps

AppAPI stellt Externe Apps über HaRP bereit. Wenn `exapps` eingeschaltet ist, aktiviert
`85exapps` `nextcloud-podman-api.service` und `nextcloud-harp.service` und registriert dann
HaRP:

```sh
occ app_api:daemon:register harp_proxy HaRP docker-install http localhost:8780 \
    http://127.0.0.1:${TCP_PORT} --net host --harp \
    --harp_frp_address 127.0.0.1:${HARP_FRP_PORT} --harp_shared_key <key> --set-default
```

HaRP läuft im Pod, daher erreichen nginx und Nextcloud es unter `localhost:8780`. Es erstellt
die ExApp-Container über den Podman-Socket, außerhalb des Pods. Sie verwenden das Host-Netzwerk.
Jede ExApp öffnet einen FRP-Tunnel zu `127.0.0.1:${HARP_FRP_PORT}`, und HaRP sendet die
Anfragen von Nextcloud darüber. Zwei Instanzen auf demselben Knoten kollidieren nicht: jede
ExApp lauscht auf dem Loopback ihres eigenen Tunnels.

ExApps rufen Nextcloud unter `http://127.0.0.1:${TCP_PORT}` auf. nginx lauscht auch innerhalb
des Pods auf diesem Port, sodass dieselbe URL aus dem Pod und vom Host aus funktioniert, ohne
das öffentliche Zertifikat. `85exapps` fügt `127.0.0.1` zu `trusted_domains` hinzu.

Ansätze, die nicht funktioniert haben:

- `--net container:<pod infra>`: HaRP akzeptiert nur `host`, `bridge` oder einen Netzwerknamen.
- Ein eigenes Podman-Netzwerk: mit pasta können dessen Container das Loopback des Knotens nicht
  erreichen.
- Die öffentliche URL als `nextcloud_url`: sie scheitert mit einem selbstsignierten Zertifikat.

Rootless Podman startet Container mit `unless-stopped` nach einem Reboot nicht.
`nextcloud-harp.service` startet nach HaRP die `nc_app_*`-Container, außer denen mit
`StoppedByUser=true`: AppAPI hat sie gestoppt, weil der Administrator die ExApp deaktiviert
hat.

Das Ausschalten der Funktion stoppt die laufenden ExApps mit `podman stop`, was auch
`StoppedByUser` setzt. `85exapps` schreibt ihre IDs in `state/exapps-running` und startet sie
erneut, wenn die Funktion wieder eingeschaltet wird.

`85exapps` wartet auf die `nextcloud-init-sync.lock` des Entrypoints, bevor es `occ` aufruft.
Wenn die Ports des registrierten Daemons von den aktuellen abweichen, schreibt es die
registrierten ExApps und ihren Zustand in `state/exapps-reinstall`, entfernt sie mit
`--force`, hebt dann die Registrierung des Daemons auf und registriert ihn erneut. Dies
geschieht nach jeder Wiederherstellung: die neue Instanz erhält neue Ports, und die
ExApp-Container sind nicht in der Sicherung, daher können die ExApps der wiederhergestellten
Datenbank ohnehin nicht laufen.

`85exapps` startet dann die transiente Unit `nextcloud-exapps-reinstall`, die
`reinstall-exapps` im Hintergrund ausführt. Es installiert jede ExApp erneut aus dem App Store,
deaktiviert die, die deaktiviert waren, und behält in `exapps-reinstall` nur die
fehlgeschlagenen. Die Wiederherstellung wartet nicht auf das Laden der Images.

## Hilfsbefehle

Führen Sie sie mit `runagent -m nextcloud-next1 <command>` aus.

| Befehl | Zweck |
| --- | --- |
| `occ` | `occ` als `www-data` in `nextcloud-app` ausführen |
| `nextcloud-db-optimize` | langsame Datenbankkorrekturen, die `occ setupchecks` meldet |
| `setup-ldap`, `setup-smtp`, `discover-smarthost`, `setup-notify_push`, `wait-startup` | werden von den Units aufgerufen, nicht von Hand |
| `setup-harp` | wird von `create-module` aufgerufen, nicht von Hand |
| `reinstall-exapps` | wird von `85exapps` nach einer Wiederherstellung gestartet, nicht von Hand |

`configure-module/30traefik` und `destroy-module/30traefik` sind leere Platzhalter. Sie
verdecken Dateien älterer Images, siehe NethServer/dev#7058.
