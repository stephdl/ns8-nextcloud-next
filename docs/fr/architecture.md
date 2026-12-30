# Architecture

[English](../architecture.md) · **Français** · [Español](../es/architecture.md) · [Italiano](../it/architecture.md) · [Deutsch](../de/architecture.md)

Le fonctionnement interne de ns8-nextcloud-next. Pour l'usage quotidien du module, consultez le
[guide de l'administrateur](admin-guide.md).

## Réseau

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

Le module est rootless. Tous les conteneurs partagent un seul pod. Ils communiquent donc par
`127.0.0.1`. Le pod publie uniquement nginx, sur `127.0.0.1:${TCP_PORT}`, le port que NS8
attribue au module. Traefik route `host` vers ce port, avec redirection de HTTP vers HTTPS.

Le pod utilise `slirp4netns:allow_host_loopback=true`. Dans le pod, `10.0.2.2` est la boucle
locale du nœud. Nextcloud y joint ldapproxy.

Le module demande à NS8 un second port, `HARP_FRP_PORT`. Le pod publie le port FRP de HaRP sur
`127.0.0.1:${HARP_FRP_PORT}`, voir [External Apps](#external-apps).

## Composants

| Conteneur | Image | Rôle |
| --- | --- | --- |
| `nextcloud-app` | `ghcr.io/stephdl/nextcloud-next-app`, à partir de `nextcloud:35-fpm-alpine` | PHP-FPM et cron, sous supervisord |
| `nextcloud-nginx` | `nginx:1.30-alpine` | serveur web, fichiers statiques, proxy `/push/` |
| `nextcloud-db` | `mariadb:12.3` | base de données |
| `nextcloud-redis` | `redis:8-alpine` | verrouillage de fichiers et cache, fichier en ajout seul |
| `nextcloud-notify_push` | `ghcr.io/stephdl/nextcloud-next-notify_push`, compilé depuis les sources | notifications push vers les clients |
| `nextcloud-harp` | `ghcr.io/nextcloud/nextcloud-appapi-harp` | démon de déploiement et proxy des External Apps, uniquement quand `exapps` est activé |

L'image de l'application ajoute à l'image officielle :

- ffmpeg, ImageMagick et le client samba, pour les aperçus et le stockage externe SMB
- les extensions PHP `bz2`, `imap` et `smbclient`
- [ns.config.php](../../nextcloud/ns.config.php) : mise à jour web désactivée, vérification des
  mises à jour désactivée, journaux vers stderr, fenêtre de maintenance à 1:00 UTC, nginx comme
  proxy de confiance
- cron avec `crond` de busybox, toutes les 5 minutes

L'image notify_push compile la version définie dans
[notify_push/Dockerfile](../../notify_push/Dockerfile) sous forme de binaire statique.

### Volumes

| Volume | Contenu |
| --- | --- |
| `nextcloud-app-data` | `/var/www/html` : code, `config.php`, applications, fichiers des utilisateurs |
| `nextcloud-db-data` | données MariaDB |
| `nextcloud-redis-data` | fichier en ajout seul de Redis |

nginx monte les volumes de `nextcloud-app` pour servir les fichiers statiques.

### Unités systemd

| Unité | Rôle |
| --- | --- |
| `nextcloud.service` | crée le pod. Les autres unités y sont liées. |
| `nextcloud-db.service` | MariaDB. Attend que `mariadb-admin ping` réponde. |
| `nextcloud-redis.service` | Redis. Attend que `redis-cli PING` réponde. |
| `nextcloud-app.service` | Nextcloud. Démarre après la base de données et Redis. |
| `nextcloud-nginx.service` | nginx |
| `nextcloud-notify_push.service` | notify_push. `setup-notify_push` écrit son environnement avant le démarrage. |
| `nextcloud-podman-api.service` | API podman rootless sur `%t/nextcloud-podman.sock`. Uniquement quand `exapps` est activé. |
| `nextcloud-harp.service` | HaRP, dans le pod. `PartOf=nextcloud.service` : un redémarrage du pod le redémarre donc. Uniquement quand `exapps` est activé. |

`nextcloud-app.service` ne fait pas qu'exécuter le conteneur :

1. Avant le démarrage, `discover-smarthost` écrit `smarthost.env` à partir du smarthost du
   cluster.
2. Après le démarrage, `wait-startup` interroge `occ status` jusqu'à ce que Nextcloud soit
   installé, en 60 essais.
3. `setup-smtp` écrit ou supprime les paramètres de messagerie dans Nextcloud.
4. `setup-ldap` lie le domaine utilisateurs et écrit les paramètres LDAP.

Un redémarrage de `nextcloud-app` applique donc de nouveau le smarthost et le domaine
utilisateurs.

## État du module

| Fichier | Écrit par | Contenu |
| --- | --- | --- |
| `config.json` | `configure-module` | l'entrée du dernier `configure-module` |
| `config.env` | `configure-module` | environnement de `nextcloud-app` : hôte, compte admin, base de données, Redis, Collabora |
| `database.env` | `configure-module` | environnement de MariaDB, avec `MARIADB_AUTO_UPGRADE=true` |
| `smarthost.env` | `discover-smarthost` | paramètres SMTP, vide quand `internal_smarthost` vaut true |
| `notify_push.env` | `setup-notify_push` | URL de la base de données et de Redis pour notify_push |
| `nginx.conf` | `create-module`, chaque mise à jour | configuration de nginx |
| `zzz_nethserver.conf` | `create-module`, chaque mise à jour | pool PHP-FPM |
| `harp.env` | `setup-harp` | clé partagée de HaRP et d'AppAPI, mode 600 |
| `environment` | core NS8, `setup-harp` | URL des images, `TCP_PORT`, `HARP_FRP_PORT`, et `LDAP_MAIL_ATTRIBUTE` quand elle est définie |

Les mots de passe de la base de données et de Redis sont fixés dans
[20configure](../../imageroot/actions/configure-module/20configure). Aucun des deux services
n'écoute en dehors du pod.

## Séquence d'installation

`configure-module` exécute ces étapes :

| Étape | Effet |
| --- | --- |
| `15traefik` | définit la route pour `host`, avec redirection de HTTP vers HTTPS et Let's Encrypt si demandé |
| `20configure` | écrit `config.env`, `database.env`, `config.json` |
| `50systemd` | active et redémarre toutes les unités |
| `80configure_collabora` | installe et règle `richdocuments` quand `collabora_host` est défini |
| `85exapps` | démarre ou arrête HaRP, enregistre le démon `harp_proxy`. Voir [External Apps](#external-apps). |
| `90apps_management` | désactive `logreader`, installe notify_push et définit son point d'accès sur `https://host/push` |

Au premier démarrage, le point d'entrée officiel installe Nextcloud avec
`NEXTCLOUD_ADMIN_USER` et `NEXTCLOUD_ADMIN_PASSWORD`. Les démarrages suivants exécutent
`occ upgrade` quand l'image contient un Nextcloud plus récent. Nextcloud ignore ces deux
variables une fois installé.

## Sauvegarde et restauration

La sauvegarde contient `volumes/nextcloud-app-data`, `state/restore/dump.sql`,
`state/config.json` et `state/harp.env`
([state-include.conf](../../imageroot/etc/state-include.conf)). `module-dump-state` écrit l'export
avec `mariadb-dump --all-databases` quand MariaDB est en cours d'exécution.
`module-cleanup-state` le supprime après la sauvegarde.

`nextcloud-db.service` monte `state/restore/` sur `/docker-entrypoint-initdb.d/`. MariaDB
exécute les fichiers de ce répertoire uniquement quand son volume de données est vide, donc sur
une instance nouvelle ou restaurée. `restore-module` lance ensuite `configure-module` avec le
`config.json` enregistré, sans `lets_encrypt`. `clone-module` fait de même.

`state/environment` n'est jamais restauré : NS8 le reconstruit. Une variable ajoutée
manuellement, comme `LDAP_MAIL_ATTRIBUTE`, est perdue.

## Mise à jour

`update-module.d` s'exécute après que le core a téléchargé les nouvelles images :

| Étape | Effet |
| --- | --- |
| `10expand_config` | réécrit `nginx.conf` et `zzz_nethserver.conf` |
| `15update_settings` | définit `trusted_proxies` et `maintenance_window_start`, désactive `logreader` |
| `17smarthost_switch` | ajoute `internal_smarthost` aux anciennes configurations |
| `20restart` | redémarre toutes les unités actives, puis attend le verrou de mise à niveau de Nextcloud |
| `50bind_user_domain` | lie le domaine utilisateurs quand le core ne l'a pas enregistré |

## Événements

| Événement | Traitement |
| --- | --- |
| `smarthost-changed` | redémarre `nextcloud-app`, qui écrit les nouveaux paramètres de messagerie |
| `user-domain-changed` | redémarre le module quand le domaine modifié est le sien |

## Actions

| Action | Rôle |
| --- | --- |
| `create-module` | exécute `setup-harp`, écrit `nginx.conf` et `zzz_nethserver.conf` |
| `configure-module` | voir [Séquence d'installation](#séquence-dinstallation) |
| `get-configuration` | `config.json` plus `lets_encrypt` tiré de la route, l'état d'installation et d'exécution, et les instances Collabora du cluster |
| `get-facts` | nombre de tous les utilisateurs et des utilisateurs actifs |
| `restore-module` | exécute `configure-module` avec les paramètres restaurés |
| `clone-module` | comme `restore-module` |

Tous les champs de configuration sont dans
[configure-module/validate-input.json](../../imageroot/actions/configure-module/validate-input.json).

## External Apps

AppAPI déploie les External Apps à travers HaRP. Quand `exapps` est activé, `85exapps` active
`nextcloud-podman-api.service` et `nextcloud-harp.service`, puis enregistre HaRP :

```sh
occ app_api:daemon:register harp_proxy HaRP docker-install http localhost:8780 \
    http://127.0.0.1:${TCP_PORT} --net host --harp \
    --harp_frp_address 127.0.0.1:${HARP_FRP_PORT} --harp_shared_key <key> --set-default
```

HaRP s'exécute dans le pod. nginx et Nextcloud le joignent donc sur `localhost:8780`. Il crée
les conteneurs des ExApps à travers le socket podman, en dehors du pod. Ils utilisent le réseau
de l'hôte. Chaque ExApp ouvre un tunnel FRP vers `127.0.0.1:${HARP_FRP_PORT}`, et HaRP y fait
passer les requêtes de Nextcloud. Deux instances sur le même nœud n'entrent pas en conflit :
chaque ExApp écoute sur la boucle locale de son propre tunnel.

Les ExApps appellent Nextcloud sur `http://127.0.0.1:${TCP_PORT}`. nginx écoute aussi sur ce
port à l'intérieur du pod. La même URL fonctionne donc depuis le pod et depuis l'hôte, sans le
certificat public. `85exapps` ajoute `127.0.0.1` à `trusted_domains`.

Choix qui n'ont pas fonctionné :

- `--net container:<pod infra>` : HaRP n'accepte que `host`, `bridge` ou un nom de réseau.
- Un réseau podman dédié : avec pasta, ses conteneurs ne peuvent pas atteindre la boucle locale
  du nœud.
- L'URL publique comme `nextcloud_url` : elle échoue avec un certificat auto-signé.

Podman rootless ne démarre pas les conteneurs `unless-stopped` après un redémarrage de la
machine. `nextcloud-harp.service` démarre les conteneurs `nc_app_*` après HaRP, sauf ceux avec
`StoppedByUser=true` : AppAPI les a arrêtés parce que l'administrateur a désactivé l'ExApp.

Désactiver la fonction arrête les ExApps en cours d'exécution avec `podman stop`, qui définit
aussi `StoppedByUser`. `85exapps` écrit leurs ID dans `state/exapps-running` et les redémarre
quand la fonction est réactivée.

`85exapps` attend le `nextcloud-init-sync.lock` du point d'entrée avant d'appeler `occ`. Quand
les ports du démon enregistré diffèrent des ports actuels, il écrit les ExApps enregistrées et
leur état dans `state/exapps-reinstall`, les supprime avec `--force`, puis désenregistre le
démon et l'enregistre de nouveau. Cela se produit après chaque restauration : la nouvelle
instance reçoit de nouveaux ports, et les conteneurs des ExApps ne sont pas dans la
sauvegarde. Les ExApps de la base de données restaurée ne pourraient donc de toute façon pas
s'exécuter.

`85exapps` démarre ensuite l'unité transitoire `nextcloud-exapps-reinstall`, qui exécute
`reinstall-exapps` en arrière-plan. Ce script réinstalle chaque ExApp depuis le magasin
d'applications, désactive celles qui étaient désactivées, et ne garde dans `exapps-reinstall`
que celles qui ont échoué. La restauration n'attend pas le téléchargement des images.

## Commandes utilitaires

Exécutez-les avec `runagent -m nextcloud-next1 <command>`.

| Commande | Rôle |
| --- | --- |
| `occ` | exécute `occ` en tant que `www-data` dans `nextcloud-app` |
| `nextcloud-db-optimize` | corrections lentes de la base de données signalées par `occ setupchecks` |
| `setup-ldap`, `setup-smtp`, `discover-smarthost`, `setup-notify_push`, `wait-startup` | appelées par les unités, pas à la main |
| `setup-harp` | appelée par `create-module`, pas à la main |
| `reinstall-exapps` | lancée par `85exapps` après une restauration, pas à la main |

`configure-module/30traefik` et `destroy-module/30traefik` sont des fichiers de remplacement
vides. Ils masquent les fichiers d'images plus anciennes, voir NethServer/dev#7058.
