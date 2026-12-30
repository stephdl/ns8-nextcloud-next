# Benutzerhandbuch

[English](../user-guide.md) · [Français](../fr/user-guide.md) · [Español](../es/user-guide.md) · [Italiano](../it/user-guide.md) · **Deutsch**

Dieses Handbuch ist für die Person, die Nextcloud verwendet. Ihr Administrator gibt Ihnen die
Adresse des Servers, zum Beispiel `https://cloud.example.org`, und Ihr Konto.

## Anmelden

Öffnen Sie die Adresse in einem Browser. Melden Sie sich mit Ihrem Firmenkonto an, demselben
wie für Ihre E-Mail oder Ihren Computer:

- bei Active Directory: Ihr Anmeldename (`john`) oder `john@ad.example.org`
- bei OpenLDAP: Ihr Anmeldename oder Ihre E-Mail-Adresse

Ihr Administrator hat Ihnen möglicherweise auch ein lokales Nextcloud-Konto mit eigenem
Passwort gegeben.

Um Ihr Passwort zu ändern, wenden Sie sich an Ihren Administrator: Firmenpasswörter werden
nicht in Nextcloud geändert. Bei einem lokalen Konto ändern Sie das Passwort unter
**Persönliche Einstellungen > Sicherheit**.

## Desktop-Client

Der Desktop-Client hält einen Ordner Ihres Computers mit Nextcloud synchron.

1. Laden Sie ihn von [nextcloud.com/install](https://nextcloud.com/install/#install-clients)
   herunter und installieren Sie ihn.
2. Wählen Sie **Log in to your Nextcloud** (bei Ihrer Nextcloud anmelden) und geben Sie die
   Serveradresse ein.
3. Der Browser öffnet sich. Melden Sie sich an und erlauben Sie den Zugriff.
4. Wählen Sie den lokalen Ordner und was synchronisiert werden soll.

Bei einem großen Konto wählen Sie **Virtuelle Dateien**, wo der Client es anbietet. Die Dateien
erscheinen dann im Ordner, werden aber erst heruntergeladen, wenn Sie sie öffnen.

## Mobile App

Installieren Sie **Nextcloud** aus dem App Store oder von Google Play. Geben Sie die
Serveradresse ein, melden Sie sich auf der Seite an, die sich öffnet, und erlauben Sie den
Zugriff. Die App kann Ihre Fotos selbstständig hochladen: aktivieren Sie in ihren
Einstellungen **Automatisches Hochladen**.

## Apps für Kalender, Kontakte und E-Mail

Wenn Ihr Administrator die Apps **Kalender** und **Kontakte** installiert hat, stellt
Nextcloud sie über CalDAV und CardDAV bereit. Öffnen Sie **Kalender** oder **Kontakte** auf der
Webseite und dann die Einstellungen unten links, um die Adresse eines Kalenders zu kopieren.
Die meisten Apps benötigen nur die Serveradresse und Ihr Konto.

Wenn die Zwei-Faktor-Authentifizierung eingeschaltet ist, können diese Apps den Code nicht
abfragen. Erstellen Sie unter **Persönliche Einstellungen > Sicherheit > Geräte & Sitzungen**
ein App-Passwort und verwenden Sie es anstelle Ihres Passworts.

## Zwei-Faktor-Authentifizierung

Ein zweiter Faktor schützt Ihr Konto, wenn Ihr Passwort bekannt wird. Sie benötigen eine
Authenticator-App auf Ihrem Telefon, etwa FreeOTP, Aegis oder Google Authenticator.

1. Öffnen Sie **Persönliche Einstellungen > Sicherheit**.
2. Haken Sie **TOTP aktivieren** an.
3. Scannen Sie den QR-Code mit der App.
4. Geben Sie den 6-stelligen Code ein, den die App anzeigt, dann **Überprüfen**.
5. Erzeugen Sie die **Backup-Codes** und bewahren Sie sie an einem sicheren Ort auf. Mit jedem
   Code können Sie sich einmal ohne das Telefon anmelden.

Ihr Administrator kann dies erzwingen: Nextcloud fordert Sie dann bei der nächsten Anmeldung
direkt nach dem Passwort auf, es einzurichten.

Wenn Sie Ihr Telefon verlieren, melden Sie sich mit einem Backup-Code an und richten TOTP erneut
ein. Ohne Backup-Codes bitten Sie Ihren Administrator, es zurückzusetzen.

## Eine Datei teilen

Klicken Sie neben einer Datei oder einem Ordner auf das Teilen-Symbol. Geben Sie den Namen
eines Kollegen ein, um innerhalb der Firma zu teilen, oder erstellen Sie einen öffentlichen
Link für jemanden außerhalb. Ein öffentlicher Link kann ein Passwort und ein Ablaufdatum haben:
verwenden Sie beides für alles Vertrauliche.

## Eine Datei wiederherstellen

Gelöschte Dateien landen unter **Gelöschte Dateien** unten links auf der Seite Dateien. Stellen
Sie sie von dort wieder her. Eine geänderte Datei behält ihre alten Versionen: öffnen Sie ihre
Details und dann den Reiter **Versionen**.
