# ns8-nextcloud-next

[English](README.md) · **Français** · [Español](README.es.md) · [Italiano](README.it.md) · [Deutsch](README.de.md)

Un module [Nextcloud](https://nextcloud.com) pour [NethServer 8](https://github.com/NethServer/ns8-core),
construit sur la dernière version de Nextcloud et sur la branche stable de ses dépendances.
C'est un fork de [ns8-nextcloud](https://github.com/NethServer/ns8-nextcloud) créé pour tester
tôt les nouvelles versions.

Il n'existe pas de migration depuis ns8-nextcloud. Installez-le comme un nouveau module, à côté
de l'ancien si nécessaire.

| Composant | Version |
| --- | --- |
| Nextcloud | 35, image officielle `fpm-alpine`, PHP 8.5 |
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

## Documentation

- [Guide de l'administrateur](docs/fr/admin-guide.md) : installation, configuration, domaine
  utilisateurs, mail, Collabora, authentification à deux facteurs, sauvegarde et restauration,
  dépannage.
- [Guide de l'utilisateur](docs/fr/user-guide.md) : pour la personne qui utilise Nextcloud. Se
  connecter, relier les clients de bureau et mobiles, configurer l'authentification à deux
  facteurs.
- [Architecture](docs/fr/architecture.md) : conteneurs, unités systemd, état du module, actions et
  ce que chacune écrit.

## Démarrage rapide

```sh
add-module ghcr.io/stephdl/nextcloud-next:latest 1
```

La sortie de la commande renvoie le nom de l'instance, par exemple `nextcloud-next1`.
Remplissez ensuite la page Paramètres, ou exécutez :

```sh
api-cli run module/nextcloud-next1/configure-module --data '{"host": "cloud.example.org", "lets_encrypt": false, "domain": "ad.example.org", "password": "Admin-pass-2026", "internal_smarthost": false}'
```

`host` et `internal_smarthost` sont obligatoires. Laissez `domain` vide pour utiliser
uniquement des comptes Nextcloud locaux. Let's Encrypt exige pour `host` un nom DNS public qui
pointe vers le nœud : ne mettez `lets_encrypt` à `true` que dans ce cas.

`password` est le mot de passe du compte `admin` de Nextcloud. Il est utilisé uniquement au
premier démarrage, quand Nextcloud s'installe. Le modifier plus tard dans Paramètres ne change
pas le compte. Voir [Mot de passe admin](docs/fr/admin-guide.md#mot-de-passe-admin).

Ouvrez `https://cloud.example.org` et connectez-vous en tant que `admin`, ou avec un compte du
domaine utilisateurs.

## Limites connues

- Il n'y a pas de chemin de mise à niveau depuis ns8-nextcloud, et pas encore de version stable
  de ce fork. Chaque future version majeure de Nextcloud devra être installée dans l'ordre :
  35, puis 36. N'en sautez aucune.
- `zzz_nethserver.conf` et `nginx.conf` sont réécrits à chaque mise à jour du module. Les
  modifications manuelles de ces fichiers sont perdues.
- Retirer le domaine utilisateurs des Paramètres ne supprime pas la configuration LDAP de
  Nextcloud. Voir
  [Changer de domaine utilisateurs](docs/fr/admin-guide.md#changer-de-domaine-utilisateurs).
- Le mot de passe MariaDB est la même valeur fixe dans toutes les instances. La base de données
  écoute uniquement à l'intérieur du pod, mais toute personne qui lit l'état du module peut
  aussi lire ce mot de passe.

## Tests

Les tests Robot Framework de [tests/](tests/) s'exécutent dans la CI sur un nœud NS8 vierge,
sous Rocky Linux 9 et Debian 13. Ils installent le module, le configurent, vérifient que
Nextcloud répond, créent un utilisateur, envoient un fichier par WebDAV et le relisent,
vérifient que Nextcloud 35 et MariaDB 12.3 sont en service, et activent puis désactivent les
External Apps. Une deuxième suite installe une External App, sauvegarde le module dans le dépôt
local du nœud, le restaure sur place, et vérifie les fichiers et le démon HaRP de la nouvelle
instance. La dernière suite supprime le module.

Le scénario de mise à jour active la forge stephdl, installe la version qui y est publiée, la
met à jour vers l'image testée, et vérifie que la configuration, u1 et son fichier sont
conservés. La CI n'exécute que le scénario d'installation tant que nextcloud-next n'est pas
publié dans la forge. Ajoutez ensuite `update` à `scenarios` dans
[test-module.yml](.github/workflows/test-module.yml).

Pour exécuter la suite sur votre propre nœud, voir
[Exécuter les tests en local](https://github.com/NethServer/ns8-github-actions/blob/v1/README.md#running-tests-locally).

## Traductions

L'interface est traduite en anglais, français, italien, allemand, espagnol, portugais,
portugais du Brésil, basque, néerlandais, arabe, tamoul et ukrainien, dans
`ui/public/i18n/<lang>/translation.json`. Ce README et les pages de `docs/` sont traduits en
français, espagnol, italien et allemand, dans `README.<lang>.md` et `docs/<lang>/`.
