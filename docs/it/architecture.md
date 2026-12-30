# Architettura

[English](../architecture.md) · [Français](../fr/architecture.md) · [Español](../es/architecture.md) · **Italiano** · [Deutsch](../de/architecture.md)

Come funziona ns8-nextcloud-next al suo interno. Per l'uso quotidiano del modulo, vedere la
[guida per l'amministratore](admin-guide.md).

## Rete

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

Il modulo è rootless. Tutti i container condividono un unico pod, quindi comunicano su
`127.0.0.1`. Il pod pubblica solo nginx, su `127.0.0.1:${TCP_PORT}`, la porta che NS8 assegna
al modulo. Traefik instrada `host` verso di essa, con reindirizzamento da HTTP a HTTPS.

Il pod usa `slirp4netns:allow_host_loopback=true`. Dentro il pod, `10.0.2.2` è il loopback del
nodo. Nextcloud raggiunge ldapproxy a questo indirizzo.

Il modulo chiede a NS8 una seconda porta, `HARP_FRP_PORT`. Il pod pubblica la porta FRP di HaRP
su `127.0.0.1:${HARP_FRP_PORT}`, vedere [App esterne](#app-esterne).

## Componenti

| Container | Immagine | Ruolo |
| --- | --- | --- |
| `nextcloud-app` | `ghcr.io/stephdl/nextcloud-next-app`, da `nextcloud:35-fpm-alpine` | PHP-FPM e cron, sotto supervisord |
| `nextcloud-nginx` | `nginx:1.30-alpine` | server web, file statici, proxy di `/push/` |
| `nextcloud-db` | `mariadb:12.3` | database |
| `nextcloud-redis` | `redis:8-alpine` | lock dei file e cache, file append-only |
| `nextcloud-notify_push` | `ghcr.io/stephdl/nextcloud-next-notify_push`, compilata dai sorgenti | notifiche push ai client |
| `nextcloud-harp` | `ghcr.io/nextcloud/nextcloud-appapi-harp` | deploy daemon e proxy delle App esterne, solo quando `exapps` è attivo |

L'immagine dell'applicazione aggiunge a quella ufficiale:

- ffmpeg, ImageMagick e il client samba, per le anteprime e l'archiviazione esterna SMB
- le estensioni PHP `bz2`, `imap` e `smbclient`
- [ns.config.php](../../nextcloud/ns.config.php): aggiornamento da web disattivato, controllo
  degli aggiornamenti disattivato, log su stderr, finestra di manutenzione alle 1:00 UTC, nginx
  come proxy attendibile
- cron tramite `crond` di busybox, ogni 5 minuti

L'immagine di notify_push compila la release indicata in
[notify_push/Dockerfile](../../notify_push/Dockerfile) come binario statico.

### Volumi

| Volume | Contenuto |
| --- | --- |
| `nextcloud-app-data` | `/var/www/html`: codice, `config.php`, app, file degli utenti |
| `nextcloud-db-data` | dati di MariaDB |
| `nextcloud-redis-data` | file append-only di Redis |

nginx monta i volumi di `nextcloud-app` per servire i file statici.

### Unità systemd

| Unità | Ruolo |
| --- | --- |
| `nextcloud.service` | crea il pod. Le altre unità sono vincolate a essa. |
| `nextcloud-db.service` | MariaDB. Attende che `mariadb-admin ping` risponda. |
| `nextcloud-redis.service` | Redis. Attende che `redis-cli PING` risponda. |
| `nextcloud-app.service` | Nextcloud. Si avvia dopo il database e Redis. |
| `nextcloud-nginx.service` | nginx |
| `nextcloud-notify_push.service` | notify_push. `setup-notify_push` scrive il suo ambiente prima dell'avvio. |
| `nextcloud-podman-api.service` | API podman rootless su `%t/nextcloud-podman.sock`. Solo quando `exapps` è attivo. |
| `nextcloud-harp.service` | HaRP, nel pod. `PartOf=nextcloud.service`, quindi un riavvio del pod lo riavvia. Solo quando `exapps` è attivo. |

`nextcloud-app.service` non si limita a eseguire il container:

1. Prima dell'avvio, `discover-smarthost` scrive `smarthost.env` a partire dallo smarthost del
   cluster.
2. Dopo l'avvio, `wait-startup` interroga `occ status` finché Nextcloud non è installato, 60
   tentativi.
3. `setup-smtp` scrive o elimina le impostazioni di posta in Nextcloud.
4. `setup-ldap` esegue il bind del dominio utenti e scrive le impostazioni LDAP.

Quindi un riavvio di `nextcloud-app` applica di nuovo lo smarthost e il dominio utenti.

## Stato del modulo

| File | Scritto da | Contenuto |
| --- | --- | --- |
| `config.json` | `configure-module` | l'input dell'ultimo `configure-module` |
| `config.env` | `configure-module` | ambiente di `nextcloud-app`: host, account admin, database, Redis, Collabora |
| `database.env` | `configure-module` | ambiente di MariaDB, con `MARIADB_AUTO_UPGRADE=true` |
| `smarthost.env` | `discover-smarthost` | impostazioni SMTP, vuoto quando `internal_smarthost` è true |
| `notify_push.env` | `setup-notify_push` | URL di database e Redis per notify_push |
| `nginx.conf` | `create-module`, ogni aggiornamento | configurazione di nginx |
| `zzz_nethserver.conf` | `create-module`, ogni aggiornamento | pool PHP-FPM |
| `harp.env` | `setup-harp` | chiave condivisa di HaRP e AppAPI, permessi 600 |
| `environment` | core NS8, `setup-harp` | URL delle immagini, `TCP_PORT`, `HARP_FRP_PORT`, e `LDAP_MAIL_ATTRIBUTE` quando impostato |

Le password del database e di Redis sono fissate in
[20configure](../../imageroot/actions/configure-module/20configure). Nessuno dei due servizi è in
ascolto fuori dal pod.

## Sequenza di installazione

`configure-module` esegue questi passi:

| Passo | Cosa fa |
| --- | --- |
| `15traefik` | imposta la route per `host`, con reindirizzamento da HTTP a HTTPS e Let's Encrypt quando richiesto |
| `20configure` | scrive `config.env`, `database.env`, `config.json` |
| `50systemd` | abilita e riavvia tutte le unità |
| `80configure_collabora` | installa e configura `richdocuments` quando `collabora_host` è impostato |
| `85exapps` | avvia o ferma HaRP, registra il daemon `harp_proxy`. Vedere [App esterne](#app-esterne). |
| `90apps_management` | disabilita `logreader`, installa notify_push e imposta il suo endpoint a `https://host/push` |

Al primo avvio, l'entrypoint ufficiale installa Nextcloud con `NEXTCLOUD_ADMIN_USER` e
`NEXTCLOUD_ADMIN_PASSWORD`. Gli avvii successivi eseguono `occ upgrade` quando l'immagine
contiene un Nextcloud più recente. Una volta installato, Nextcloud ignora queste due variabili.

## Backup e ripristino

Il backup contiene `volumes/nextcloud-app-data`, `state/restore/dump.sql`, `state/config.json`
e `state/harp.env` ([state-include.conf](../../imageroot/etc/state-include.conf)).
`module-dump-state` scrive il dump con `mariadb-dump --all-databases` quando MariaDB è in
esecuzione. `module-cleanup-state` lo elimina dopo il backup.

`nextcloud-db.service` monta `state/restore/` su `/docker-entrypoint-initdb.d/`. MariaDB esegue
i file presenti lì solo quando il suo volume dei dati è vuoto, quindi su un'istanza nuova o
ripristinata. `restore-module` esegue poi `configure-module` con il `config.json` salvato,
senza `lets_encrypt`. `clone-module` fa lo stesso.

`state/environment` non viene mai ripristinato: NS8 lo ricrea. Una variabile aggiunta a mano,
come `LDAP_MAIL_ATTRIBUTE`, va persa.

## Aggiornamento

`update-module.d` viene eseguito dopo che il core ha scaricato le nuove immagini:

| Passo | Cosa fa |
| --- | --- |
| `10expand_config` | riscrive `nginx.conf` e `zzz_nethserver.conf` |
| `15update_settings` | imposta `trusted_proxies` e `maintenance_window_start`, disabilita `logreader` |
| `17smarthost_switch` | aggiunge `internal_smarthost` alle vecchie configurazioni |
| `20restart` | riavvia tutte le unità attive, poi attende il lock di aggiornamento di Nextcloud |
| `50bind_user_domain` | esegue il bind del dominio utenti quando il core non lo ha registrato |

## Eventi

| Evento | Gestore |
| --- | --- |
| `smarthost-changed` | riavvia `nextcloud-app`, che scrive le nuove impostazioni di posta |
| `user-domain-changed` | riavvia il modulo quando il dominio modificato è il suo |

## Azioni

| Azione | Scopo |
| --- | --- |
| `create-module` | esegue `setup-harp`, scrive `nginx.conf` e `zzz_nethserver.conf` |
| `configure-module` | vedere [Sequenza di installazione](#sequenza-di-installazione) |
| `get-configuration` | `config.json` più `lets_encrypt` ricavato dalla route, stato di installazione e di esecuzione, e le istanze Collabora del cluster |
| `get-facts` | conteggio di tutti gli utenti e degli utenti attivi |
| `restore-module` | esegue `configure-module` con le impostazioni ripristinate |
| `clone-module` | come `restore-module` |

Tutti i campi di configurazione sono in
[configure-module/validate-input.json](../../imageroot/actions/configure-module/validate-input.json).

## App esterne

AppAPI distribuisce le App esterne tramite HaRP. Quando `exapps` è attivo, `85exapps` abilita
`nextcloud-podman-api.service` e `nextcloud-harp.service`, poi registra HaRP:

```sh
occ app_api:daemon:register harp_proxy HaRP docker-install http localhost:8780 \
    http://127.0.0.1:${TCP_PORT} --net host --harp \
    --harp_frp_address 127.0.0.1:${HARP_FRP_PORT} --harp_shared_key <key> --set-default
```

HaRP gira nel pod, quindi nginx e Nextcloud lo raggiungono su `localhost:8780`. Crea i
container delle ExApps tramite il socket di podman, fuori dal pod. Questi usano la rete
dell'host. Ogni ExApp apre un tunnel FRP verso `127.0.0.1:${HARP_FRP_PORT}`, e HaRP vi fa
passare le richieste di Nextcloud. Due istanze sullo stesso nodo non entrano in conflitto: ogni
ExApp è in ascolto sul loopback del proprio tunnel.

Le ExApps chiamano Nextcloud su `http://127.0.0.1:${TCP_PORT}`. nginx è in ascolto su questa
porta anche dentro il pod, quindi lo stesso URL funziona dal pod e dall'host, senza il
certificato pubblico. `85exapps` aggiunge `127.0.0.1` a `trusted_domains`.

Scelte che non hanno funzionato:

- `--net container:<pod infra>`: HaRP accetta solo `host`, `bridge` o il nome di una rete.
- Una rete podman dedicata: con pasta, i suoi container non possono raggiungere il loopback del
  nodo.
- L'URL pubblico come `nextcloud_url`: fallisce con un certificato autofirmato.

Podman rootless non avvia i container `unless-stopped` dopo un riavvio del sistema.
`nextcloud-harp.service` avvia i container `nc_app_*` dopo HaRP, tranne quelli con
`StoppedByUser=true`: AppAPI li ha fermati perché l'amministratore ha disabilitato la ExApp.

Disattivare la funzione ferma le ExApps in esecuzione con `podman stop`, che imposta anche
`StoppedByUser`. `85exapps` scrive i loro ID in `state/exapps-running` e le avvia di nuovo
quando la funzione viene riattivata.

`85exapps` attende il `nextcloud-init-sync.lock` dell'entrypoint prima di chiamare `occ`.
Quando le porte del daemon registrato differiscono da quelle attuali, scrive le ExApps
registrate e il loro stato in `state/exapps-reinstall`, le rimuove con `--force`, poi annulla
la registrazione del daemon e lo registra di nuovo. Questo accade dopo ogni ripristino: la
nuova istanza riceve nuove porte, e i container delle ExApps non sono nel backup, quindi le
ExApps del database ripristinato non possono comunque funzionare.

`85exapps` avvia poi l'unità transitoria `nextcloud-exapps-reinstall`, che esegue
`reinstall-exapps` in background. Installa di nuovo ogni ExApp dall'app store, disabilita
quelle che erano disabilitate, e conserva in `exapps-reinstall` solo quelle per cui
l'operazione è fallita. Il ripristino non attende il download delle immagini.

## Comandi di supporto

Eseguirli con `runagent -m nextcloud-next1 <command>`.

| Comando | Scopo |
| --- | --- |
| `occ` | esegue `occ` come `www-data` in `nextcloud-app` |
| `nextcloud-db-optimize` | correzioni lente del database segnalate da `occ setupchecks` |
| `setup-ldap`, `setup-smtp`, `discover-smarthost`, `setup-notify_push`, `wait-startup` | richiamati dalle unità, non a mano |
| `setup-harp` | richiamato da `create-module`, non a mano |
| `reinstall-exapps` | avviato da `85exapps` dopo un ripristino, non a mano |

`configure-module/30traefik` e `destroy-module/30traefik` sono segnaposto vuoti. Nascondono i
file di immagini precedenti, vedere NethServer/dev#7058.
