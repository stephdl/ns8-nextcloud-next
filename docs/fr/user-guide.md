# Guide de l'utilisateur

[English](../user-guide.md) · **Français** · [Español](../es/user-guide.md) · [Italiano](../it/user-guide.md) · [Deutsch](../de/user-guide.md)

Ce guide s'adresse à la personne qui utilise Nextcloud. Votre administrateur vous donne
l'adresse du serveur, par exemple `https://cloud.example.org`, et votre compte.

## Se connecter

Ouvrez l'adresse dans un navigateur. Connectez-vous avec votre compte d'entreprise, le même que
pour votre messagerie ou votre ordinateur :

- avec Active Directory : votre identifiant (`john`) ou `john@ad.example.org`
- avec OpenLDAP : votre identifiant ou votre adresse email

Votre administrateur peut aussi vous avoir donné un compte Nextcloud local, avec son propre mot
de passe.

Pour changer votre mot de passe, demandez à votre administrateur : les mots de passe
d'entreprise ne se changent pas dans Nextcloud. Le mot de passe d'un compte local se change
dans **Paramètres personnels > Sécurité**.

## Client de bureau

Le client de bureau synchronise un dossier de votre ordinateur avec Nextcloud.

1. Téléchargez-le depuis [nextcloud.com/install](https://nextcloud.com/install/#install-clients)
   et installez-le.
2. Choisissez **Log in to your Nextcloud** (Se connecter à votre Nextcloud) et saisissez
   l'adresse du serveur.
3. Le navigateur s'ouvre. Connectez-vous et autorisez l'accès.
4. Choisissez le dossier local et les éléments à synchroniser.

Pour un compte volumineux, choisissez **Fichiers virtuels** quand le client le propose. Les
fichiers apparaissent alors dans le dossier mais ne sont téléchargés que lorsque vous les
ouvrez.

## Application mobile

Installez **Nextcloud** depuis l'App Store ou Google Play. Saisissez l'adresse du serveur,
connectez-vous dans la page qui s'ouvre, et autorisez l'accès. L'application peut envoyer vos
photos toute seule : activez **Téléversement automatique** dans ses paramètres.

## Applications d'agenda, de contacts et de messagerie

Quand votre administrateur a installé les applications **Agenda** et **Contacts**, Nextcloud
les partage avec CalDAV et CardDAV. Ouvrez **Agenda** ou **Contacts** dans la page web, puis
les paramètres en bas à gauche, pour copier l'adresse d'un agenda. La plupart des applications
n'ont besoin que de l'adresse du serveur et de votre compte.

Quand l'authentification à deux facteurs est activée, ces applications ne peuvent pas demander
le code. Créez un mot de passe d'application dans **Paramètres personnels > Sécurité >
Appareils & sessions** et utilisez-le à la place de votre mot de passe.

## Authentification à deux facteurs

Un second facteur protège votre compte quand votre mot de passe fuite. Il vous faut une
application d'authentification sur votre téléphone, comme FreeOTP, Aegis ou Google
Authenticator.

1. Ouvrez **Paramètres personnels > Sécurité**.
2. Cochez **Activer les mots de passe à usage unique (TOTP)**.
3. Scannez le code QR avec l'application.
4. Saisissez le code à 6 chiffres affiché par l'application, puis **Vérifier**.
5. Générez les **codes de récupération** et conservez-les en lieu sûr. Chaque code permet de
   vous connecter une seule fois sans le téléphone.

Votre administrateur peut l'imposer : Nextcloud vous demande alors de le configurer juste après
la saisie de votre mot de passe, à la connexion suivante.

Si vous perdez votre téléphone, connectez-vous avec un code de récupération et configurez à
nouveau TOTP. Sans code de récupération, demandez à votre administrateur de le réinitialiser.

## Partager un fichier

Cliquez sur l'icône de partage à côté d'un fichier ou d'un dossier. Saisissez le nom d'un
collègue pour le partager au sein de l'entreprise, ou créez un lien public pour une personne
extérieure. Un lien public peut avoir un mot de passe et une date d'expiration : utilisez les
deux pour tout contenu privé.

## Restaurer un fichier

Les fichiers supprimés vont dans **Fichiers supprimés**, en bas à gauche de la page Fichiers.
Restaurez-les depuis cet endroit. Un fichier que vous avez modifié garde ses anciennes
versions : ouvrez ses détails, puis l'onglet **Versions**.
