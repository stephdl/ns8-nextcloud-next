# Guida utente

[English](../user-guide.md) · [Français](../fr/user-guide.md) · [Español](../es/user-guide.md) · **Italiano** · [Deutsch](../de/user-guide.md)

Questa guida è per chi usa Nextcloud. L'amministratore fornisce l'indirizzo del server, per
esempio `https://cloud.example.org`, e l'account.

## Accesso

Aprire l'indirizzo in un browser. Accedere con il proprio account aziendale, lo stesso usato
per la posta o per il computer:

- con Active Directory: il proprio nome di accesso (`john`) oppure `john@ad.example.org`
- con OpenLDAP: il proprio nome di accesso o l'indirizzo email

L'amministratore può anche aver fornito un account locale di Nextcloud, con una propria
password.

Per cambiare la password, rivolgersi all'amministratore: le password aziendali non si cambiano
in Nextcloud. Per un account locale, la password si cambia in
**Impostazioni personali > Sicurezza**.

## Client desktop

Il client desktop mantiene una cartella del computer sincronizzata con Nextcloud.

1. Scaricarlo da [nextcloud.com/install](https://nextcloud.com/install/#install-clients) e
   installarlo.
2. Scegliere **Log in to your Nextcloud** (accedi al tuo Nextcloud) e digitare l'indirizzo del
   server.
3. Si apre il browser. Accedere e autorizzare l'accesso.
4. Scegliere la cartella locale e cosa sincronizzare.

Per un account di grandi dimensioni, scegliere **File virtuali** dove il client offre questa
opzione. I file compaiono allora nella cartella ma vengono scaricati solo quando si aprono.

## App mobile

Installare **Nextcloud** dall'App Store o da Google Play. Digitare l'indirizzo del server,
accedere nella pagina che si apre, e autorizzare l'accesso. L'app può caricare le foto
automaticamente: attivare **Caricamento automatico** nelle sue impostazioni.

## App di calendario, contatti e posta

Quando l'amministratore ha installato le app **Calendario** e **Contatti**, Nextcloud le
condivide tramite CalDAV e CardDAV. Aprire **Calendario** o **Contatti** nella pagina web, poi
le impostazioni in basso a sinistra, per copiare l'indirizzo di un calendario. Alla maggior
parte delle app bastano l'indirizzo del server e il proprio account.

Quando l'autenticazione a due fattori è attiva, queste app non possono chiedere il codice.
Creare una password per app in
**Impostazioni personali > Sicurezza > Dispositivi e sessioni** e usarla al posto della propria
password.

## Autenticazione a due fattori

Un secondo fattore protegge l'account se la password viene divulgata. Occorre un'app di
autenticazione sul telefono, come FreeOTP, Aegis o Google Authenticator.

1. Aprire **Impostazioni personali > Sicurezza**.
2. Selezionare **Abilita TOTP**.
3. Scansionare il codice QR con l'app.
4. Digitare il codice a 6 cifre mostrato dall'app, poi **Verifica**.
5. Generare i **codici di backup** e conservarli in un luogo sicuro. Ogni codice consente di
   accedere una sola volta senza il telefono.

L'amministratore può renderla obbligatoria: in tal caso Nextcloud chiede di configurarla subito
dopo la password, all'accesso successivo.

Se si perde il telefono, accedere con un codice di backup e configurare di nuovo TOTP. Senza
codici di backup, chiedere all'amministratore di reimpostarlo.

## Condividere un file

Fare clic sull'icona di condivisione accanto a un file o a una cartella. Digitare il nome di un
collega per condividerlo all'interno dell'azienda, oppure creare un link pubblico per una
persona esterna. Un link pubblico può avere una password e una data di scadenza: usarle
entrambe per tutto ciò che è riservato.

## Ripristinare un file

I file eliminati finiscono in **File eliminati**, in basso a sinistra nella pagina File.
Ripristinarli da lì. Un file modificato conserva le versioni precedenti: aprire i suoi
dettagli, poi la scheda **Versioni**.
