# Guida per l'amministratore

[English](../admin-guide.md) · [Français](../fr/admin-guide.md) · [Español](../es/admin-guide.md) · **Italiano** · [Deutsch](../de/admin-guide.md)

Questa guida è per l'amministratore NS8 che gestisce il modulo. Chi usa Nextcloud ha la propria
[guida utente](user-guide.md). Il funzionamento interno del modulo è descritto in
[architettura](architecture.md).

Gli esempi usano l'istanza `nextcloud-next1`.

## Installazione

```sh
add-module ghcr.io/stephdl/nextcloud-next:latest 1
```

L'output del comando restituisce il nome dell'istanza:

```text
{'module_id': 'nextcloud-next1', 'image_name': 'nextcloud-next', 'image_url': 'ghcr.io/stephdl/nextcloud-next:latest'}
```

Il modulo non si avvia finché non viene configurato.

## Pagina Stato

La pagina Stato del modulo mostra il nome host con un link a Nextcloud, il nodo, il backup, i
log di sistema, i servizi in errore, le immagini e i volumi. **Riavvia l'applicazione** riavvia
tutti i container del modulo. Nextcloud non è disponibile per qualche secondo.

## Configurazione

Compilare la pagina Impostazioni, oppure eseguire `configure-module`:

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

La prima esecuzione installa Nextcloud e richiede alcuni minuti.

### Campi

| Campo | Obbligatorio | Significato |
| --- | --- | --- |
| `host` | sì | Nome host di Nextcloud. Traefik lo instrada verso il modulo, ed è l'unico dominio attendibile. |
| `internal_smarthost` | sì | `false`: le impostazioni dello smarthost del cluster vengono applicate a ogni avvio. `true`: la posta si configura nel pannello di amministrazione di Nextcloud. Vedere [Posta](#posta). |
| `lets_encrypt` | no | Richiede un certificato Let's Encrypt per `host`. Serve un nome DNS pubblico che punti al nodo. |
| `domain` | no | Dominio utenti del cluster. Vuoto significa solo account locali di Nextcloud. |
| `password` | no | Password dell'account `admin`, usata solo alla prima installazione. Predefinita `Nethesis,1234`. |
| `collabora_host` | no | Nome host di un'istanza Collabora. Vedere [Collabora Online](#collabora-online). |
| `tls_verify_collabora` | no | Verifica il certificato di Collabora. |
| `exapps` | no | Esegue il deploy daemon delle App esterne. Predefinito `false`. Vedere [App esterne](#app-esterne). |

Ogni esecuzione di `configure-module` riavvia tutti i container del modulo. Gli utenti perdono
la sessione per circa un minuto.

### Password di admin

Nextcloud legge `password` solo quando si installa, al primo avvio. In seguito, modificare il
campo non modifica l'account `admin`. Cambiare la password in Nextcloud, oppure:

```sh
runagent -m nextcloud-next1 occ user:resetpassword admin
```

## Dominio utenti

Impostare `domain` su un dominio utenti del cluster, interno o esterno, OpenLDAP o Active
Directory. Nextcloud legge allora i suoi utenti e gruppi tramite ldapproxy. Le impostazioni
LDAP vengono riscritte a ogni avvio di `nextcloud-app`, quindi una modifica fatta nella pagina
LDAP di Nextcloud non viene mantenuta.

Gli utenti accedono con:

- OpenLDAP: `uid` o `mail`.
- Active Directory: `sAMAccountName` (`john`) o `userPrincipalName` (`john@ad.example.org`).

### Indirizzo email degli utenti AD

Con Active Directory, per impostazione predefinita Nextcloud prende l'indirizzo email di un
utente da `userPrincipalName`. Questo è il nome di accesso AD, non sempre l'indirizzo email
reale. Per leggere invece l'attributo `mail`, e consentire agli utenti di accedere anche con
esso:

```sh
runagent -m nextcloud-next1 python3 -c "import agent; agent.set_env('LDAP_MAIL_ATTRIBUTE', 'mail')"
runagent -m nextcloud-next1 systemctl --user restart nextcloud-app
```

Questa variabile non ha effetto con OpenLDAP, che usa sempre `mail`. Un ripristino non la
mantiene: impostarla di nuovo sull'istanza ripristinata.

### Trovare l'ID di un utente

Gli utenti LDAP hanno un ID interno di Nextcloud, un UUID, non il loro nome di accesso:

```sh
runagent -m nextcloud-next1 occ user:list
```

```text
  - admin: admin
  - 0A1B2C3D-0000-4000-8000-000000000001: John Doe (john.doe)
```

Usare questo ID in ogni comando `occ` che riguarda un utente.

### Cambiare il dominio utenti

Impostare il nuovo dominio nelle Impostazioni. Il modulo ne esegue il bind e scrive le nuove
impostazioni LDAP. Svuotare il campo non rimuove la vecchia configurazione LDAP da Nextcloud.
Per smettere di usare LDAP:

```sh
runagent -m nextcloud-next1 occ ldap:set-config s01 ldapConfigurationActive 0
```

## Posta

Con `internal_smarthost` impostato a `false`, il modulo copia in Nextcloud le impostazioni
dello smarthost del cluster a ogni avvio di `nextcloud-app`, e di nuovo quando lo smarthost
cambia. La posta viene inviata come `no-reply@<domain of host>`. Un certificato autofirmato
dello smarthost è accettato quando lo smarthost è impostato per saltare la verifica TLS.

Con `false` e senza smarthost del cluster, il modulo elimina le impostazioni SMTP inserite nel
pannello di amministrazione di Nextcloud.

Con `true`, il modulo non tocca le impostazioni di posta. Configurarle in
**Impostazioni di amministrazione > Impostazioni di base**.

## Collabora Online

Installare prima il modulo Collabora nel cluster. Poi selezionarlo nelle Impostazioni, oppure
impostare `collabora_host` sul suo nome host. Il modulo installa e abilita l'app
**Nextcloud Office** (`richdocuments`) e la indirizza a `https://<collabora_host>`. Lasciare
disattivato `tls_verify_collabora` solo quando Collabora ha un certificato autofirmato.

Svuotare il campo non disabilita l'app. Se necessario, disabilitarla in Nextcloud.

## App esterne

Le App esterne (ExApps) sono app di Nextcloud distribuite come container, per lo più in Python.
La maggior parte esegue funzioni di IA sul server, senza inviare dati a servizi esterni.
Esempi: Local Machine Translation (`translate2`), Speech-To-Text (`stt_whisper2`), il modello
locale di Nextcloud Assistant (`llm2`).

Attivare **App esterne** nelle Impostazioni, oppure impostare `exapps` a `true`. Il modulo
avvia allora HaRP, il proxy di AppAPI, e lo registra come deploy daemon predefinito
`harp_proxy`. Installare le ExApps dall'app store di Nextcloud, sotto **External apps** (app
esterne), come qualsiasi altra app.

Cose da sapere prima di attivarle:

- Le immagini sono grandi. `translate2` occupa circa 3 GB. Risiedono nella home dell'utente del
  modulo, sul disco del nodo.
- Le ExApps girano sulla CPU. Non c'è accesso alla GPU. La traduzione funziona bene, un modello
  linguistico locale risponde in alcuni minuti.
- Le ExApps e i loro dati non sono inclusi nel backup. Dopo un ripristino, il modulo le
  installa di nuovo dall'app store in background, con il loro stato abilitato o disabilitato. I
  loro dati partono vuoti. Una ExApp non presente nell'app store, o un nodo senza internet,
  richiede un'installazione manuale. Si può seguire con
  `runagent -m nextcloud-next1 journalctl --user -u nextcloud-exapps-reinstall`.
- HaRP controlla i container dell'utente del modulo tramite l'API di podman. Su Rocky Linux
  gira senza isolamento SELinux, perché altrimenti SELinux blocca il socket.

Disattivare la funzione ferma HaRP e le ExApps. I loro container e dati restano, quindi
riattivandola ritornano. Per rimuovere definitivamente una ExApp, rimuoverla prima in
Nextcloud.

Dopo un riavvio del sistema o del modulo, le ExApps ripartono, tranne quelle disabilitate in
Nextcloud.

## Autenticazione a due fattori

Vedere la
[documentazione di Nextcloud](https://docs.nextcloud.com/server/stable/admin_manual/configuration_user/two_factor-auth.html)
per tutte le opzioni. L'app TOTP fa parte di Nextcloud. Gli utenti la configurano
autonomamente, vedere la [guida utente](user-guide.md#autenticazione-a-due-fattori).

Renderla obbligatoria per tutti gli utenti:

```sh
runagent -m nextcloud-next1 occ twofactorauth:enforce --on
```

Gli utenti senza un secondo fattore devono configurarlo all'accesso successivo. Per limitare
l'obbligo ad alcuni gruppi, aggiungere `--group <group>` o `--exclude <group>`. Controllare la
policy con `occ twofactorauth:enforce`, disattivarla con `occ twofactorauth:enforce --off`.

### Un utente ha perso l'app di autenticazione

```sh
runagent -m nextcloud-next1 occ twofactorauth:disable 0A1B2C3D-0000-4000-8000-000000000001 totp
```

Questo comando elimina il secret TOTP, quindi la vecchia voce nell'app smette di funzionare.
All'accesso successivo l'utente configura di nuovo TOTP con un nuovo codice QR: subito quando
TOTP è obbligatorio, altrimenti in **Impostazioni personali > Sicurezza**. I codici di backup
non contano come secondo fattore e non permettono di saltare questo passo.

Controllare il risultato:

```sh
runagent -m nextcloud-next1 occ twofactorauth:state 0A1B2C3D-0000-4000-8000-000000000001
```

Non eseguire `occ twofactorauth:cleanup totp`: rimuove TOTP per tutti gli utenti.

## Eseguire occ

```sh
runagent -m nextcloud-next1 occ <args>
```

Esempi: `occ status`, `occ setupchecks`, `occ app:list`, `occ user:list`.

## Ottimizzare PHP-FPM

Le impostazioni del pool FPM sono in `zzz_nethserver.conf`, nello stato del modulo:

```sh
runagent -m nextcloud-next1 vi zzz_nethserver.conf
runagent -m nextcloud-next1 systemctl --user restart nextcloud-app
```

Il valore predefinito è `pm.max_children = 50`. Un aggiornamento del modulo e un ripristino
riscrivono il file con i valori predefiniti. Tenere nota delle proprie modifiche.

PHP ha un limite di memoria di 1024M. Gli upload sono limitati a 10G da nginx.

## Manutenzione del database

Alcune correzioni del database richieste da Nextcloud sono troppo lente per essere eseguite
durante un aggiornamento. Eseguirle fuori dall'orario di lavoro:

```sh
runagent -m nextcloud-next1 nextcloud-db-optimize
```

Lo script legge `occ setupchecks` ed esegue solo le correzioni segnalate: il formato delle
righe delle tabelle, le migrazioni dei mimetype in sospeso e gli indici mancanti.

## Backup e ripristino

Il backup del cluster contiene il volume `nextcloud-app-data`, con i file di tutti gli utenti,
il codice di Nextcloud e `config.php`. Contiene anche un dump del database, eseguito con
`mariadb-dump` all'inizio del backup, e le impostazioni del modulo. Redis non viene salvato:
contiene solo cache e lock.

Gli utenti possono continuare a lavorare durante il backup. Un file caricato mentre il backup è
in corso può trovarsi nel volume ma non nel dump, o viceversa. Eseguire il backup di notte.

### Ripristino

Il ripristino crea una nuova istanza, per esempio `nextcloud-next2`, sul nodo scelto. MariaDB
carica il dump al primo avvio, poi il modulo esegue `configure-module` con le impostazioni
salvate. Let's Encrypt viene disattivato sull'istanza ripristinata. Riattivarlo nelle
Impostazioni quando il nome host punta al nodo.

L'istanza ripristinata mantiene lo stesso nome host. Quando la vecchia istanza è ancora in
esecuzione, entrambe rispondono allo stesso nome e Traefik ne sceglie una. Rimuovere la vecchia
istanza, oppure assegnare alla nuova un altro nome host.

Non vengono ripristinati: `LDAP_MAIL_ATTRIBUTE`, le modifiche a `zzz_nethserver.conf` e le App
esterne. Impostarli di nuovo.

### Clonazione e spostamento

La clonazione copia i volumi in una nuova istanza con le stesse impostazioni. Presenta lo
stesso problema di due istanze con un unico nome host. Lo spostamento mantiene tutto e rimuove
la sorgente.

## Aggiornamento

```sh
update-module nextcloud-next1
```

L'aggiornamento riavvia i container. Al primo avvio la nuova immagine di `nextcloud-app` esegue
autonomamente l'aggiornamento di Nextcloud, e MariaDB aggiorna le sue tabelle di sistema. Gli
utenti vedono una pagina di manutenzione fino al termine.

Nextcloud non può saltare una versione major. Aggiornare una versione major alla volta.

## Disinstallazione

```sh
remove-module --no-preserve nextcloud-next1
```

Questo comando elimina i volumi, quindi tutti i file e il database.

## Risoluzione dei problemi

**Nextcloud mostra "Accedi tramite un dominio non attendibile".** Il browser ha usato un nome
diverso da `host`. Usare `host`, oppure modificarlo nelle Impostazioni.

**I controlli di configurazione indicano che l'ultimo job in background è stato eseguito 56 anni
fa.** L'istanza è nuova. Cron viene eseguito ogni 5 minuti dentro `nextcloud-app`. Controllare
di nuovo dopo questo intervallo.

**Gli utenti LDAP non riescono ad accedere.** Controllare il dominio utenti nel cluster, poi:

```sh
runagent -m nextcloud-next1 occ ldap:test-config s01
```

**Un servizio è fermo.**

```sh
runagent -m nextcloud-next1 systemctl --user --failed
runagent -m nextcloud-next1 podman logs --tail 50 nextcloud-app
```

Ogni container scrive nel journal con il proprio nome: `nextcloud-app`, `nextcloud-db`,
`nextcloud-redis`, `nextcloud-nginx`, `nextcloud-notify_push`. I log di tutte le istanze sul
nodo usano gli stessi nomi, quindi filtrare per orario oppure usare `podman logs` come sopra.
