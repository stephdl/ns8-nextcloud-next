# Administrationshandbuch

[English](../admin-guide.md) · [Français](../fr/admin-guide.md) · [Español](../es/admin-guide.md) · [Italiano](../it/admin-guide.md) · **Deutsch**

Dieses Handbuch ist für den NS8-Administrator, der das Modul betreibt. Die Person, die
Nextcloud verwendet, hat ein eigenes [Benutzerhandbuch](user-guide.md). Wie das Modul intern
funktioniert, steht in der [Architektur](architecture.md).

Die Beispiele verwenden die Instanz `nextcloud-next1`.

## Installation

```sh
add-module ghcr.io/stephdl/nextcloud-next:latest 1
```

Die Ausgabe des Befehls liefert den Namen der Instanz:

```text
{'module_id': 'nextcloud-next1', 'image_name': 'nextcloud-next', 'image_url': 'ghcr.io/stephdl/nextcloud-next:latest'}
```

Das Modul startet erst, wenn es konfiguriert ist.

## Statusseite

Die Seite Status des Moduls zeigt den Hostnamen mit einem Link zu Nextcloud, den Knoten, die
Sicherung, die Systemlogs, die fehlgeschlagenen Dienste, die Images und die Volumes.
**Anwendung neu starten** startet alle Container des Moduls neu. Nextcloud ist für einige
Sekunden nicht erreichbar.

## Konfiguration

Füllen Sie die Seite Einstellungen aus, oder führen Sie `configure-module` aus:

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

Der erste Lauf installiert Nextcloud und dauert einige Minuten.

### Felder

| Feld | Erforderlich | Bedeutung |
| --- | --- | --- |
| `host` | ja | Hostname von Nextcloud. Traefik leitet ihn zum Modul weiter, und er ist die einzige vertrauenswürdige Domain. |
| `internal_smarthost` | ja | `false`: die Smarthost-Einstellungen des Clusters werden bei jedem Start angewendet. `true`: E-Mail wird im Nextcloud-Admin-Panel eingestellt. Siehe [E-Mail](#e-mail). |
| `lets_encrypt` | nein | Ein Let's-Encrypt-Zertifikat für `host` anfordern. Benötigt einen öffentlichen DNS-Namen, der auf den Knoten zeigt. |
| `domain` | nein | Benutzerdomäne des Clusters. Leer bedeutet nur lokale Nextcloud-Konten. |
| `password` | nein | Passwort des Kontos `admin`, nur bei der ersten Installation verwendet. Standard `Nethesis,1234`. |
| `collabora_host` | nein | Hostname einer Collabora-Instanz. Siehe [Collabora Online](#collabora-online). |
| `tls_verify_collabora` | nein | Das Zertifikat von Collabora prüfen. |
| `exapps` | nein | Den Deploy-Daemon für Externe Apps ausführen. Standard `false`. Siehe [Externe Apps](#externe-apps). |

Jeder Lauf von `configure-module` startet alle Container des Moduls neu. Die Benutzer verlieren
ihre Sitzung für etwa eine Minute.

### Admin-Passwort

Nextcloud liest `password` nur, wenn es sich selbst installiert, beim ersten Start. Danach
ändert eine Änderung des Feldes das Konto `admin` nicht. Ändern Sie es in Nextcloud, oder mit:

```sh
runagent -m nextcloud-next1 occ user:resetpassword admin
```

## Benutzerdomäne

Setzen Sie `domain` auf eine Benutzerdomäne des Clusters, intern oder extern, OpenLDAP oder
Active Directory. Nextcloud liest dann seine Benutzer und Gruppen über ldapproxy. Die
LDAP-Einstellungen werden bei jedem Start von `nextcloud-app` neu geschrieben, eine auf der
LDAP-Seite von Nextcloud vorgenommene Änderung bleibt daher nicht erhalten.

Die Benutzer melden sich an mit:

- OpenLDAP: `uid` oder `mail`.
- Active Directory: `sAMAccountName` (`john`) oder `userPrincipalName` (`john@ad.example.org`).

### E-Mail-Adresse von AD-Benutzern

Bei Active Directory übernimmt Nextcloud die E-Mail-Adresse eines Benutzers standardmäßig aus
`userPrincipalName`. Das ist der AD-Anmeldename, nicht immer die echte E-Mail-Adresse. Um
stattdessen das Attribut `mail` zu lesen und die Anmeldung auch damit zuzulassen:

```sh
runagent -m nextcloud-next1 python3 -c "import agent; agent.set_env('LDAP_MAIL_ATTRIBUTE', 'mail')"
runagent -m nextcloud-next1 systemctl --user restart nextcloud-app
```

Diese Variable hat bei OpenLDAP keine Wirkung, das immer `mail` verwendet. Eine
Wiederherstellung behält sie nicht: setzen Sie sie auf der wiederhergestellten Instanz erneut.

### Die ID eines Benutzers finden

LDAP-Benutzer haben eine interne Nextcloud-ID, eine UUID, nicht ihren Anmeldenamen:

```sh
runagent -m nextcloud-next1 occ user:list
```

```text
  - admin: admin
  - 0A1B2C3D-0000-4000-8000-000000000001: John Doe (john.doe)
```

Verwenden Sie diese ID in jedem `occ`-Befehl, der einen Benutzer betrifft.

### Die Benutzerdomäne ändern

Legen Sie die neue Domäne in den Einstellungen fest. Das Modul bindet sie und schreibt die
neuen LDAP-Einstellungen. Das Leeren des Feldes entfernt die alte LDAP-Konfiguration nicht aus
Nextcloud. Um LDAP nicht mehr zu verwenden:

```sh
runagent -m nextcloud-next1 occ ldap:set-config s01 ldapConfigurationActive 0
```

## E-Mail

Wenn `internal_smarthost` auf `false` steht, kopiert das Modul die Smarthost-Einstellungen des
Clusters bei jedem Start von `nextcloud-app` nach Nextcloud, und erneut, wenn sich der
Smarthost ändert. E-Mails gehen als `no-reply@<domain of host>` hinaus. Ein selbstsigniertes
Smarthost-Zertifikat wird akzeptiert, wenn beim Smarthost die TLS-Prüfung ausgeschaltet ist.

Bei `false` und ohne Smarthost im Cluster löscht das Modul die im Nextcloud-Admin-Panel
eingegebenen SMTP-Einstellungen.

Bei `true` rührt das Modul die E-Mail-Einstellungen nicht an. Legen Sie sie unter
**Administrationseinstellungen > Grundeinstellungen** fest.

## Collabora Online

Installieren Sie zuerst das Collabora-Modul auf dem Cluster. Wählen Sie es dann in den
Einstellungen aus, oder setzen Sie `collabora_host` auf seinen Hostnamen. Das Modul installiert
und aktiviert die App **Nextcloud Office** (`richdocuments`) und lässt sie auf
`https://<collabora_host>` zeigen. Lassen Sie `tls_verify_collabora` nur dann ausgeschaltet,
wenn Collabora ein selbstsigniertes Zertifikat hat.

Das Leeren des Feldes deaktiviert die App nicht. Deaktivieren Sie sie bei Bedarf in Nextcloud.

## Externe Apps

Externe Apps (ExApps) sind Nextcloud-Apps, die als Container ausgeliefert werden, meist in
Python. Die meisten führen KI auf dem Server aus, ohne Daten an einen externen Dienst zu
senden. Beispiele: Local Machine Translation (`translate2`), Speech-To-Text (`stt_whisper2`),
das lokale Modell des Nextcloud Assistant (`llm2`).

Schalten Sie in den Einstellungen **Externe Apps** ein, oder setzen Sie `exapps` auf `true`.
Das Modul startet dann HaRP, den Proxy von AppAPI, und registriert ihn als
Standard-Deploy-Daemon `harp_proxy`. Installieren Sie ExApps aus dem App Store von Nextcloud,
unter **Externe Apps**, wie jede andere App.

Was Sie vor dem Einschalten wissen sollten:

- Die Images sind groß. `translate2` belegt etwa 3 GB. Sie liegen im Home-Verzeichnis des
  Modulbenutzers, auf der Festplatte des Knotens.
- ExApps laufen auf der CPU. Es gibt keinen GPU-Zugriff. Die Übersetzung funktioniert gut, ein
  lokales Sprachmodell antwortet in Minuten.
- ExApps und ihre Daten sind nicht in der Sicherung enthalten. Nach einer Wiederherstellung
  installiert das Modul sie im Hintergrund erneut aus dem App Store, mit ihrem aktivierten oder
  deaktivierten Zustand. Ihre Daten beginnen leer. Eine ExApp, die nicht im App Store ist, oder
  ein Knoten ohne Internet erfordert eine manuelle Installation. Verfolgen Sie den Vorgang mit
  `runagent -m nextcloud-next1 journalctl --user -u nextcloud-exapps-reinstall`.
- HaRP steuert die Container des Modulbenutzers über die Podman-API. Unter Rocky Linux läuft es
  ohne SELinux-Isolation, weil SELinux den Socket sonst blockiert.

Das Ausschalten der Funktion stoppt HaRP und die ExApps. Ihre Container und Daten bleiben,
sodass das erneute Einschalten sie zurückbringt. Um eine ExApp endgültig zu entfernen,
entfernen Sie sie zuerst in Nextcloud.

Nach einem Reboot oder einem Neustart des Moduls starten die ExApps wieder, außer den in
Nextcloud deaktivierten.

## Zwei-Faktor-Authentifizierung

Alle Optionen beschreibt die
[Nextcloud-Dokumentation](https://docs.nextcloud.com/server/stable/admin_manual/configuration_user/two_factor-auth.html)
(auf Englisch). Die TOTP-App ist Teil von Nextcloud. Die Benutzer richten sie selbst ein, siehe
das [Benutzerhandbuch](user-guide.md#zwei-faktor-authentifizierung).

Für alle Benutzer erzwingen:

```sh
runagent -m nextcloud-next1 occ twofactorauth:enforce --on
```

Benutzer ohne zweiten Faktor müssen ihn bei der nächsten Anmeldung einrichten. Um dies auf
bestimmte Gruppen zu beschränken, fügen Sie `--group <group>` oder `--exclude <group>` hinzu.
Prüfen Sie die Richtlinie mit `occ twofactorauth:enforce`, beenden Sie sie mit
`occ twofactorauth:enforce --off`.

### Ein Benutzer hat die Authenticator-App verloren

```sh
runagent -m nextcloud-next1 occ twofactorauth:disable 0A1B2C3D-0000-4000-8000-000000000001 totp
```

Dies löscht das TOTP-Geheimnis, sodass der alte Eintrag in der App nicht mehr funktioniert. Bei
der nächsten Anmeldung richtet der Benutzer TOTP mit einem neuen QR-Code erneut ein: sofort,
wenn TOTP erzwungen ist, sonst unter **Persönliche Einstellungen > Sicherheit**. Backup-Codes
zählen nicht als zweiter Faktor und ersetzen diesen Schritt nicht.

Das Ergebnis prüfen:

```sh
runagent -m nextcloud-next1 occ twofactorauth:state 0A1B2C3D-0000-4000-8000-000000000001
```

Führen Sie nicht `occ twofactorauth:cleanup totp` aus: es entfernt TOTP für alle Benutzer.

## occ ausführen

```sh
runagent -m nextcloud-next1 occ <args>
```

Beispiele: `occ status`, `occ setupchecks`, `occ app:list`, `occ user:list`.

## PHP-FPM anpassen

Die Einstellungen des FPM-Pools stehen in `zzz_nethserver.conf`, im State-Verzeichnis des Moduls:

```sh
runagent -m nextcloud-next1 vi zzz_nethserver.conf
runagent -m nextcloud-next1 systemctl --user restart nextcloud-app
```

Der Standard ist `pm.max_children = 50`. Ein Modul-Update und eine Wiederherstellung schreiben
die Datei wieder mit den Standardwerten. Notieren Sie sich Ihre Änderungen.

PHP hat ein Speicherlimit von 1024M. Uploads sind durch nginx auf 10G begrenzt.

## Datenbankwartung

Einige Datenbankkorrekturen, die Nextcloud verlangt, sind zu langsam, um während eines Updates
zu laufen. Führen Sie sie außerhalb der Bürozeiten aus:

```sh
runagent -m nextcloud-next1 nextcloud-db-optimize
```

Das Skript liest `occ setupchecks` und führt nur die dort gemeldeten Korrekturen aus: das
Zeilenformat der Tabellen, ausstehende Mimetype-Migrationen und fehlende Indizes.

## Sicherung und Wiederherstellung

Die Cluster-Sicherung enthält das Volume `nextcloud-app-data`, mit den Dateien aller Benutzer,
dem Nextcloud-Code und `config.php`. Sie enthält außerdem einen Dump der Datenbank, der zu
Beginn der Sicherung mit `mariadb-dump` erstellt wird, und die Moduleinstellungen. Redis wird
nicht gesichert: es enthält nur Caches und Sperren.

Die Benutzer können während der Sicherung weiterarbeiten. Eine Datei, die während der Sicherung
hochgeladen wird, kann im Volume enthalten sein, aber nicht im Dump, oder umgekehrt. Führen Sie
die Sicherung nachts aus.

### Wiederherstellung

Die Wiederherstellung erstellt eine neue Instanz, zum Beispiel `nextcloud-next2`, auf dem
Knoten Ihrer Wahl. MariaDB lädt den Dump beim ersten Start, danach führt das Modul
`configure-module` mit den gespeicherten Einstellungen aus. Let's Encrypt ist auf der
wiederhergestellten Instanz ausgeschaltet. Schalten Sie es in den Einstellungen wieder ein,
sobald der Hostname auf den Knoten zeigt.

Die wiederhergestellte Instanz behält denselben Hostnamen. Wenn die alte Instanz noch läuft,
antworten beide unter demselben Namen und Traefik wählt eine aus. Entfernen Sie die alte
Instanz, oder geben Sie der neuen einen anderen Hostnamen.

Nicht wiederhergestellt werden: `LDAP_MAIL_ATTRIBUTE`, Änderungen an `zzz_nethserver.conf` und
Externe Apps. Legen Sie diese erneut fest.

### Klonen und Verschieben

Das Klonen kopiert die Volumes in eine neue Instanz mit denselben Einstellungen. Es hat
dasselbe Problem mit zwei Instanzen unter einem Hostnamen. Das Verschieben behält alles und
entfernt die Quelle.

## Update

```sh
update-module nextcloud-next1
```

Das Update startet die Container neu. Beim ersten Start führt das neue `nextcloud-app`-Image
das Nextcloud-Upgrade selbst durch, und MariaDB aktualisiert seine Systemtabellen. Die Benutzer
sehen bis zum Abschluss eine Wartungsseite.

Nextcloud kann keine Hauptversion überspringen. Aktualisieren Sie jeweils nur eine
Hauptversion.

## Deinstallation

```sh
remove-module --no-preserve nextcloud-next1
```

Dadurch werden die Volumes gelöscht, also alle Dateien und die Datenbank.

## Fehlerbehebung

**Nextcloud meldet „Zugriff über eine nicht vertrauenswürdige Domain“.** Der Browser hat einen
anderen Namen als `host` verwendet. Verwenden Sie `host`, oder ändern Sie ihn in den
Einstellungen.

**Die Setup-Prüfungen melden, dass der letzte Hintergrundjob vor 56 Jahren lief.** Die Instanz
ist neu. Cron läuft alle 5 Minuten innerhalb von `nextcloud-app`. Sehen Sie danach erneut nach.

**LDAP-Benutzer können sich nicht anmelden.** Prüfen Sie die Benutzerdomäne im Cluster, dann:

```sh
runagent -m nextcloud-next1 occ ldap:test-config s01
```

**Ein Dienst ist ausgefallen.**

```sh
runagent -m nextcloud-next1 systemctl --user --failed
runagent -m nextcloud-next1 podman logs --tail 50 nextcloud-app
```

Jeder Container protokolliert unter seinem eigenen Namen ins Journal: `nextcloud-app`,
`nextcloud-db`, `nextcloud-redis`, `nextcloud-nginx`, `nextcloud-notify_push`. Die Logs aller
Instanzen auf dem Knoten verwenden dieselben Namen, filtern Sie daher nach Zeit oder verwenden
Sie `podman logs` wie oben.
