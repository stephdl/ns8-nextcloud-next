# Guide de l'administrateur

[English](../admin-guide.md) · **Français** · [Español](../es/admin-guide.md) · [Italiano](../it/admin-guide.md) · [Deutsch](../de/admin-guide.md)

Ce guide s'adresse à l'administrateur NS8 qui exploite le module. La personne qui utilise
Nextcloud a son propre [guide de l'utilisateur](user-guide.md). Le fonctionnement interne du
module est décrit dans la page [architecture](architecture.md).

Les exemples utilisent l'instance `nextcloud-next1`.

## Installation

```sh
add-module ghcr.io/stephdl/nextcloud-next:latest 1
```

La sortie de la commande renvoie le nom de l'instance :

```text
{'module_id': 'nextcloud-next1', 'image_name': 'nextcloud-next', 'image_url': 'ghcr.io/stephdl/nextcloud-next:latest'}
```

Le module ne démarre pas tant qu'il n'est pas configuré.

## Page État

La page État du module affiche le nom d'hôte avec un lien vers Nextcloud, le nœud, la
sauvegarde, les journaux système, les services en échec, les images et les volumes.
**Redémarrer l'application** redémarre tous les conteneurs du module. Nextcloud est
indisponible pendant quelques secondes.

## Configuration

Remplissez la page Paramètres, ou lancez `configure-module` :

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

La première exécution installe Nextcloud et prend quelques minutes.

### Champs

| Champ | Obligatoire | Signification |
| --- | --- | --- |
| `host` | oui | Nom d'hôte de Nextcloud. Traefik le route vers le module, et c'est le seul domaine approuvé. |
| `internal_smarthost` | oui | `false` : les réglages du smarthost du cluster sont appliqués à chaque démarrage. `true` : le mail se configure dans l'interface d'administration de Nextcloud. Voir [Mail](#mail). |
| `lets_encrypt` | non | Demander un certificat Let's Encrypt pour `host`. Exige un nom DNS public pointant vers le nœud. |
| `domain` | non | Domaine utilisateurs du cluster. Vide signifie comptes Nextcloud locaux uniquement. |
| `password` | non | Mot de passe du compte `admin`, utilisé uniquement à la première installation. Valeur par défaut `Nethesis,1234`. |
| `collabora_host` | non | Nom d'hôte d'une instance Collabora. Voir [Collabora Online](#collabora-online). |
| `tls_verify_collabora` | non | Vérifier le certificat de Collabora. |
| `exapps` | non | Exécuter le démon de déploiement des External Apps. Valeur par défaut `false`. Voir [External Apps](#external-apps). |

Chaque exécution de `configure-module` redémarre tous les conteneurs du module. Les
utilisateurs perdent leur session pendant environ une minute.

### Mot de passe admin

Nextcloud lit `password` uniquement quand il s'installe, au premier démarrage. Ensuite,
modifier le champ ne change pas le compte `admin`. Changez-le dans Nextcloud, ou avec :

```sh
runagent -m nextcloud-next1 occ user:resetpassword admin
```

## Domaine utilisateurs

Définissez `domain` sur un domaine utilisateurs du cluster, interne ou externe, OpenLDAP ou
Active Directory. Nextcloud lit alors ses utilisateurs et ses groupes à travers ldapproxy. Les
paramètres LDAP sont réécrits à chaque démarrage de `nextcloud-app`. Une modification faite
dans la page LDAP de Nextcloud ne dure donc pas.

Les utilisateurs se connectent avec :

- OpenLDAP : `uid` ou `mail`.
- Active Directory : `sAMAccountName` (`john`) ou `userPrincipalName` (`john@ad.example.org`).

### Adresse email des utilisateurs AD

Avec Active Directory, Nextcloud prend par défaut l'adresse email d'un utilisateur dans
`userPrincipalName`. Il s'agit de l'identifiant de connexion AD, pas toujours de la véritable
adresse email. Pour lire plutôt l'attribut `mail`, et permettre aussi aux utilisateurs de se
connecter avec :

```sh
runagent -m nextcloud-next1 python3 -c "import agent; agent.set_env('LDAP_MAIL_ATTRIBUTE', 'mail')"
runagent -m nextcloud-next1 systemctl --user restart nextcloud-app
```

Cette variable n'a aucun effet avec OpenLDAP, qui utilise toujours `mail`. Une restauration ne
la conserve pas : définissez-la de nouveau sur l'instance restaurée.

### Trouver l'ID d'un utilisateur

Les utilisateurs LDAP ont un ID Nextcloud interne, un UUID, et non leur identifiant de
connexion :

```sh
runagent -m nextcloud-next1 occ user:list
```

```text
  - admin: admin
  - 0A1B2C3D-0000-4000-8000-000000000001: John Doe (john.doe)
```

Utilisez cet ID dans toute commande `occ` qui concerne un utilisateur.

### Changer de domaine utilisateurs

Définissez le nouveau domaine dans Paramètres. Le module le lie et écrit les nouveaux
paramètres LDAP. Vider le champ ne supprime pas l'ancienne configuration LDAP de Nextcloud.
Pour cesser d'utiliser LDAP :

```sh
runagent -m nextcloud-next1 occ ldap:set-config s01 ldapConfigurationActive 0
```

## Mail

Avec `internal_smarthost` à `false`, le module copie les réglages du smarthost du cluster dans
Nextcloud à chaque démarrage de `nextcloud-app`, et de nouveau quand le smarthost change. Les
emails partent avec l'expéditeur `no-reply@<domain of host>`. Un certificat de smarthost
auto-signé est accepté quand le smarthost est réglé pour ignorer la vérification TLS.

Avec `false` et sans smarthost de cluster, le module supprime les paramètres SMTP saisis dans
l'interface d'administration de Nextcloud.

Avec `true`, le module ne touche pas aux paramètres de messagerie. Définissez-les dans
**Paramètres d'administration > Paramètres de base**.

## Collabora Online

Installez d'abord le module Collabora sur le cluster. Ensuite, choisissez-le dans Paramètres,
ou définissez `collabora_host` sur son nom d'hôte. Le module installe et active l'application
**Nextcloud Office** (`richdocuments`) et la fait pointer vers `https://<collabora_host>`. Ne
laissez `tls_verify_collabora` désactivé que lorsque Collabora a un certificat auto-signé.

Vider le champ ne désactive pas l'application. Désactivez-la dans Nextcloud si nécessaire.

## External Apps

Les External Apps (ExApps) sont des applications Nextcloud livrées sous forme de conteneurs,
principalement en Python. La plupart exécutent de l'IA sur le serveur, sans envoyer de données
à un service extérieur. Exemples : Local Machine Translation (`translate2`), Speech-To-Text
(`stt_whisper2`), le modèle local de Nextcloud Assistant (`llm2`).

Activez **Applications externes** dans Paramètres, ou définissez `exapps` à `true`. Le module
démarre alors HaRP, le proxy d'AppAPI, et l'enregistre comme démon de déploiement par défaut
`harp_proxy`. Installez les ExApps depuis le magasin d'applications de Nextcloud, sous
**Applications externes**, comme toute autre application.

Points à connaître avant de l'activer :

- Les images sont volumineuses. `translate2` occupe environ 3 GB. Elles sont stockées dans le
  répertoire personnel de l'utilisateur du module, sur le disque du nœud.
- Les ExApps s'exécutent sur le CPU. Il n'y a aucun accès au GPU. La traduction fonctionne
  bien. Un modèle de langage local répond en plusieurs minutes.
- Les ExApps et leurs données ne sont pas dans la sauvegarde. Après une restauration, le module
  les réinstalle en arrière-plan depuis le magasin d'applications, avec leur état activé ou
  désactivé. Leurs données repartent vides. Une ExApp absente du magasin d'applications, ou un
  nœud sans accès à Internet, demande une installation manuelle. Suivez l'opération avec
  `runagent -m nextcloud-next1 journalctl --user -u nextcloud-exapps-reinstall`.
- HaRP contrôle les conteneurs de l'utilisateur du module à travers l'API podman. Il s'exécute
  sans isolation SELinux sur Rocky Linux, car SELinux bloquerait sinon le socket.

Désactiver la fonction arrête HaRP et les ExApps. Leurs conteneurs et leurs données restent. La
réactiver les fait donc revenir. Pour supprimer définitivement une ExApp, supprimez-la d'abord
dans Nextcloud.

Après un redémarrage de la machine ou du module, les ExApps redémarrent, sauf celles qui sont
désactivées dans Nextcloud.

## Authentification à deux facteurs

Consultez la [documentation de Nextcloud](https://docs.nextcloud.com/server/stable/admin_manual/configuration_user/two_factor-auth.html)
pour toutes les options. L'application TOTP fait partie de Nextcloud. Les utilisateurs la
configurent eux-mêmes, voir le
[guide de l'utilisateur](user-guide.md#authentification-à-deux-facteurs).

Imposez-la à tous les utilisateurs :

```sh
runagent -m nextcloud-next1 occ twofactorauth:enforce --on
```

Les utilisateurs sans second facteur doivent le configurer à leur connexion suivante. Pour
limiter l'obligation à certains groupes, ajoutez `--group <group>` ou `--exclude <group>`.
Vérifiez la règle avec `occ twofactorauth:enforce`. Arrêtez-la avec
`occ twofactorauth:enforce --off`.

### Un utilisateur a perdu l'application d'authentification

```sh
runagent -m nextcloud-next1 occ twofactorauth:disable 0A1B2C3D-0000-4000-8000-000000000001 totp
```

Cette commande supprime le secret TOTP. L'ancienne entrée dans l'application cesse donc de
fonctionner. À la connexion suivante, l'utilisateur configure à nouveau TOTP avec un nouveau
code QR : immédiatement quand TOTP est imposé, sinon dans
**Paramètres personnels > Sécurité**. Les codes de récupération ne comptent pas comme second
facteur et ne permettent pas d'éviter cette étape.

Vérifiez le résultat :

```sh
runagent -m nextcloud-next1 occ twofactorauth:state 0A1B2C3D-0000-4000-8000-000000000001
```

N'exécutez pas `occ twofactorauth:cleanup totp` : cette commande supprime TOTP pour tous les
utilisateurs.

## Exécuter occ

```sh
runagent -m nextcloud-next1 occ <args>
```

Exemples : `occ status`, `occ setupchecks`, `occ app:list`, `occ user:list`.

## Régler PHP-FPM

Les réglages du pool FPM sont dans `zzz_nethserver.conf`, dans l'état du module :

```sh
runagent -m nextcloud-next1 vi zzz_nethserver.conf
runagent -m nextcloud-next1 systemctl --user restart nextcloud-app
```

La valeur par défaut est `pm.max_children = 50`. Une mise à jour du module et une restauration
réécrivent le fichier avec les valeurs par défaut. Gardez une trace de vos modifications.

PHP a une limite de mémoire de 1024M. Les envois de fichiers sont limités à 10G par nginx.

## Maintenance de la base de données

Certaines corrections de la base de données demandées par Nextcloud sont trop lentes pour être
exécutées pendant une mise à jour. Lancez-les en dehors des heures de bureau :

```sh
runagent -m nextcloud-next1 nextcloud-db-optimize
```

Le script lit `occ setupchecks` et n'exécute que les corrections signalées : le format de ligne
des tables, les migrations de types MIME en attente et les index manquants.

## Sauvegarde et restauration

La sauvegarde du cluster contient le volume `nextcloud-app-data`, avec les fichiers de tous les
utilisateurs, le code de Nextcloud et `config.php`. Elle contient aussi un export de la base de
données, réalisé avec `mariadb-dump` au début de la sauvegarde, et les paramètres du module.
Redis n'est pas sauvegardé : il ne contient que des caches et des verrous.

Les utilisateurs peuvent continuer à travailler pendant la sauvegarde. Un fichier envoyé
pendant la sauvegarde peut se trouver dans le volume mais pas dans l'export, ou l'inverse.
Lancez la sauvegarde la nuit.

### Restauration

La restauration crée une nouvelle instance, par exemple `nextcloud-next2`, sur le nœud que vous
choisissez. MariaDB charge l'export à son premier démarrage, puis le module lance
`configure-module` avec les paramètres enregistrés. Let's Encrypt est désactivé sur l'instance
restaurée. Réactivez-le dans Paramètres une fois que le nom d'hôte pointe vers le nœud.

L'instance restaurée garde le même nom d'hôte. Quand l'ancienne instance fonctionne toujours,
les deux répondent au même nom et Traefik en choisit une. Supprimez l'ancienne instance, ou
donnez un autre nom d'hôte à la nouvelle.

Ne sont pas restaurés : `LDAP_MAIL_ATTRIBUTE`, les modifications de `zzz_nethserver.conf` et
les External Apps. Définissez-les de nouveau.

### Clonage et déplacement

Le clonage copie les volumes vers une nouvelle instance avec les mêmes paramètres. Il pose le
même problème de deux instances sur un seul nom d'hôte. Le déplacement conserve tout et
supprime la source.

## Mise à jour

```sh
update-module nextcloud-next1
```

La mise à jour redémarre les conteneurs. À son premier démarrage, la nouvelle image
`nextcloud-app` exécute elle-même la mise à niveau de Nextcloud, et MariaDB met à niveau ses
tables système. Les utilisateurs voient une page de maintenance jusqu'à la fin.

Nextcloud ne peut pas sauter une version majeure. Mettez à jour une version majeure à la fois.

## Désinstallation

```sh
remove-module --no-preserve nextcloud-next1
```

Cette commande supprime les volumes, donc tous les fichiers et la base de données.

## Dépannage

**Nextcloud affiche « Accès à partir d'un domaine non approuvé ».** Le navigateur a utilisé un
autre nom que `host`. Utilisez `host`, ou modifiez-le dans Paramètres.

**Les vérifications de configuration indiquent que la dernière tâche de fond s'est exécutée il
y a 56 ans.** L'instance est neuve. Cron s'exécute toutes les 5 minutes dans `nextcloud-app`.
Regardez de nouveau après ce délai.

**Les utilisateurs LDAP ne peuvent pas se connecter.** Vérifiez le domaine utilisateurs dans le
cluster, puis exécutez :

```sh
runagent -m nextcloud-next1 occ ldap:test-config s01
```

**Un service est arrêté.**

```sh
runagent -m nextcloud-next1 systemctl --user --failed
runagent -m nextcloud-next1 podman logs --tail 50 nextcloud-app
```

Chaque conteneur écrit dans le journal sous son propre nom : `nextcloud-app`, `nextcloud-db`,
`nextcloud-redis`, `nextcloud-nginx`, `nextcloud-notify_push`. Les journaux de toutes les
instances du nœud utilisent les mêmes noms. Filtrez donc par date ou utilisez `podman logs`
comme ci-dessus.
