# ns8-nextcloud-next

[English](README.md) · [Français](README.fr.md) · [Español](README.es.md) · [Italiano](README.it.md) · **Deutsch**

Ein [Nextcloud](https://nextcloud.com)-Modul für
[NethServer 8](https://github.com/NethServer/ns8-core), aufgebaut auf dem neuesten
Nextcloud-Release und dem stabilen Zweig seiner Abhängigkeiten. Es ist ein Fork von
[ns8-nextcloud](https://github.com/NethServer/ns8-nextcloud), um neue Versionen früh zu testen.

Es gibt keine Migration von ns8-nextcloud. Installieren Sie es als neues Modul, bei Bedarf
neben dem alten.

| Komponente | Version |
| --- | --- |
| Nextcloud | 35, offizielles `fpm-alpine`-Image, PHP 8.5 |
| MariaDB | 12.3 LTS |
| Redis | 8 |
| nginx | 1.30 stable |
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

## Dokumentation

- [Administrationshandbuch](docs/de/admin-guide.md): Installation, Konfiguration, Benutzerdomäne,
  E-Mail, Collabora, Zwei-Faktor-Authentifizierung, Sicherung und Wiederherstellung,
  Fehlerbehebung.
- [Benutzerhandbuch](docs/de/user-guide.md): für die Person, die Nextcloud verwendet. Anmelden,
  Desktop- und Mobil-Clients verbinden, Zwei-Faktor-Authentifizierung einrichten.
- [Architektur](docs/de/architecture.md): Container, Systemd-Units, State-Verzeichnis des Moduls,
  Aktionen und was jede davon schreibt.

## Schnellstart

```sh
add-module ghcr.io/stephdl/nextcloud-next:latest 1
```

Die Ausgabe des Befehls liefert den Namen der Instanz, zum Beispiel `nextcloud-next1`. Füllen
Sie dann die Seite Einstellungen aus, oder führen Sie aus:

```sh
api-cli run module/nextcloud-next1/configure-module --data '{"host": "cloud.example.org", "lets_encrypt": false, "domain": "ad.example.org", "password": "Admin-pass-2026", "internal_smarthost": false}'
```

`host` und `internal_smarthost` sind erforderlich. Lassen Sie `domain` leer, um nur lokale
Nextcloud-Konten zu verwenden. Let's Encrypt benötigt für `host` einen öffentlichen DNS-Namen,
der auf den Knoten zeigt: setzen Sie `lets_encrypt` nur dann auf `true`.

`password` ist das Passwort des Nextcloud-Kontos `admin`. Es wird nur beim ersten Start
verwendet, wenn Nextcloud sich selbst installiert. Eine spätere Änderung in den Einstellungen
ändert das Konto nicht. Siehe [Admin-Passwort](docs/de/admin-guide.md#admin-passwort).

Öffnen Sie `https://cloud.example.org` und melden Sie sich als `admin` an, oder mit einem Konto
der Benutzerdomäne.

## Bekannte Einschränkungen

- Kein Upgrade-Pfad von ns8-nextcloud, und noch kein stabiles Release dieses Forks. Jede
  künftige Nextcloud-Hauptversion muss der Reihe nach installiert werden: 35, dann 36.
  Überspringen Sie keine.
- `zzz_nethserver.conf` und `nginx.conf` werden bei jedem Modul-Update neu geschrieben.
  Manuelle Änderungen daran gehen verloren.
- Das Entfernen der Benutzerdomäne aus den Einstellungen entfernt die LDAP-Konfiguration nicht
  aus Nextcloud. Siehe
  [Die Benutzerdomäne ändern](docs/de/admin-guide.md#die-benutzerdomäne-ändern).
- Das MariaDB-Passwort ist in jeder Instanz derselbe feste Wert. Die Datenbank lauscht nur
  innerhalb des Pods, aber jeder, der das State-Verzeichnis des Moduls liest,
  liest es ebenfalls.

## Tests

Die Robot-Framework-Tests in [tests/](tests/) laufen in der CI auf einem frischen NS8-Knoten,
unter Rocky Linux 9 und Debian 13. Sie installieren das Modul, konfigurieren es, prüfen, dass
Nextcloud antwortet, erstellen einen Benutzer, laden eine Datei per WebDAV hoch und lesen sie
zurück, prüfen, dass Nextcloud 35 und MariaDB 12.3 laufen, und schalten Externe Apps ein und
aus. Eine zweite Testsuite installiert eine externe App, sichert das Modul in das lokale
Repository des Knotens, stellt es an Ort und Stelle wieder her und prüft die Dateien und den
HaRP-Daemon der neuen Instanz. Die letzte Testsuite entfernt das Modul.

Das Update-Szenario aktiviert die stephdl-Forge, installiert das dort veröffentlichte Release,
aktualisiert es auf das zu testende Image und prüft, dass die Konfiguration, u1 und seine Datei
erhalten bleiben. Die CI führt nur das Installationsszenario aus, bis nextcloud-next in der
Forge veröffentlicht ist. Fügen Sie dann `update` zu `scenarios` in
[test-module.yml](.github/workflows/test-module.yml) hinzu.

Um die Testsuite auf Ihrem eigenen Knoten auszuführen, siehe
[Running tests locally](https://github.com/NethServer/ns8-github-actions/blob/v1/README.md#running-tests-locally)
(auf Englisch).

## Übersetzungen

Die Oberfläche ist ins Englische, Französische, Italienische, Deutsche, Spanische,
Portugiesische, brasilianische Portugiesisch, Baskische, Niederländische, Arabische, Tamilische
und Ukrainische übersetzt, in `ui/public/i18n/<lang>/translation.json`. Diese README und die
Seiten in `docs/` sind ins Französische, Spanische, Italienische und Deutsche übersetzt, in
`README.<lang>.md` und `docs/<lang>/`.
