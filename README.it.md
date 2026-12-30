# ns8-nextcloud-next

[English](README.md) · [Français](README.fr.md) · [Español](README.es.md) · **Italiano** · [Deutsch](README.de.md)

Un modulo [Nextcloud](https://nextcloud.com) per
[NethServer 8](https://github.com/NethServer/ns8-core), basato sull'ultima release di Nextcloud
e sul ramo stable delle sue dipendenze. È un fork di
[ns8-nextcloud](https://github.com/NethServer/ns8-nextcloud) creato per provare in anticipo le
nuove versioni.

Non esiste una migrazione da ns8-nextcloud. Installarlo come nuovo modulo, accanto al vecchio
se necessario.

| Componente | Versione |
| --- | --- |
| Nextcloud | 35, immagine ufficiale `fpm-alpine`, PHP 8.5 |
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

## Documentazione

- [Guida per l'amministratore](docs/it/admin-guide.md): installazione, configurazione, dominio
  utenti, posta, Collabora, autenticazione a due fattori, backup e ripristino, risoluzione dei
  problemi.
- [Guida utente](docs/it/user-guide.md): per chi usa Nextcloud. Accesso, collegamento dei client
  desktop e mobili, configurazione dell'autenticazione a due fattori.
- [Architettura](docs/it/architecture.md): container, unità systemd, stato del modulo, azioni e
  cosa scrive ciascuna.

## Avvio rapido

```sh
add-module ghcr.io/stephdl/nextcloud-next:latest 1
```

L'output del comando restituisce il nome dell'istanza, per esempio `nextcloud-next1`. Compilare
poi la pagina Impostazioni, oppure:

```sh
api-cli run module/nextcloud-next1/configure-module --data '{"host": "cloud.example.org", "lets_encrypt": false, "domain": "ad.example.org", "password": "Admin-pass-2026", "internal_smarthost": false}'
```

`host` e `internal_smarthost` sono obbligatori. Lasciare vuoto `domain` per usare solo gli
account locali di Nextcloud. Let's Encrypt richiede per `host` un nome DNS pubblico che punti al
nodo: impostare `lets_encrypt` a `true` solo in questo caso.

`password` è la password dell'account `admin` di Nextcloud. Viene usata solo al primo avvio,
quando Nextcloud si installa. Modificarla in seguito nelle Impostazioni non modifica l'account.
Vedere [Password di admin](docs/it/admin-guide.md#password-di-admin).

Aprire `https://cloud.example.org` e accedere come `admin`, oppure con un account del dominio
utenti.

## Limiti noti

- Non esiste un percorso di aggiornamento da ns8-nextcloud, e non c'è ancora una release
  stabile di questo fork. Ogni futura versione major di Nextcloud deve essere installata in
  ordine: 35, poi 36. Non saltarne nessuna.
- `zzz_nethserver.conf` e `nginx.conf` vengono riscritti a ogni aggiornamento del modulo. Le
  modifiche manuali a questi file vanno perse.
- La rimozione del dominio utenti dalle Impostazioni non rimuove la configurazione LDAP da
  Nextcloud. Vedere [Cambiare il dominio utenti](docs/it/admin-guide.md#cambiare-il-dominio-utenti).
- La password di MariaDB è lo stesso valore fisso in tutte le istanze. Il database è in ascolto
  solo dentro il pod, ma chiunque legga lo stato del modulo legge anche la password.

## Test

I test Robot Framework in [tests/](tests/) girano nella CI su un nodo NS8 nuovo, con Rocky
Linux 9 e Debian 13. Installano il modulo, lo configurano, verificano che Nextcloud risponda,
creano un utente, caricano un file con WebDAV e lo rileggono, verificano che siano in
esecuzione Nextcloud 35 e MariaDB 12.3, e attivano e disattivano le App esterne. Una seconda
suite installa un'App esterna, esegue il backup del modulo nel repository locale del nodo, lo
ripristina sul posto, e verifica i file e il demone HaRP della nuova istanza. L'ultima suite
rimuove il modulo.

Lo scenario di aggiornamento abilita la forge di stephdl, installa la release lì pubblicata, la
aggiorna all'immagine da testare, e verifica che la configurazione, u1 e il suo file restino.
La CI esegue solo lo scenario di installazione finché nextcloud-next non sarà pubblicato nella
forge. Aggiungere allora `update` a `scenarios` in
[test-module.yml](.github/workflows/test-module.yml).

Per eseguire la suite sul proprio nodo, vedere
[Running tests locally](https://github.com/NethServer/ns8-github-actions/blob/v1/README.md#running-tests-locally).

## Traduzioni

L'interfaccia è tradotta in inglese, francese, italiano, tedesco, spagnolo, portoghese,
portoghese brasiliano, basco, olandese, arabo, tamil e ucraino, in
`ui/public/i18n/<lang>/translation.json`. Questo README e le pagine di `docs/` sono tradotti in
francese, spagnolo, italiano e tedesco, in `README.<lang>.md` e `docs/<lang>/`.
