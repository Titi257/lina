<div align="center">

<img src="lina-icon.png" width="128" alt="Lina"/>

# Lina

[🇬🇧 English](README.md) · **🇫🇷 Français** · [🇪🇸 Español](README.es.md) · [🇩🇪 Deutsch](README.de.md)

Un softphone SIP natif pour macOS : clair, rapide, confidentiel.

[**⬇︎ Télécharger Lina.dmg**](https://github.com/Titi257/lina/releases/latest/download/Lina.dmg)

</div>

---

Passez et recevez vos appels sur votre Mac avec n'importe quel opérateur SIP ou standard téléphonique (Asterisk, FreePBX, 3CX, OVH et autres). Application universelle (Intel et Apple Silicon), en onze langues (français, anglais, espagnol, allemand, italien, portugais du Brésil, néerlandais, turc, russe, polonais et ukrainien), selon la langue de votre Mac ou celle choisie dans les Préférences de Lina.

- **Des appels qui fonctionnent :** mise en attente, transfert aveugle et supervisé, conférence à trois, double appel avec bascule en un clic, clavier DTMF, indicateur de messagerie vocale, raison claire quand un appel échoue (occupé, numéro inconnu).
- **Lina répond pour vous (Lina Pro) :** elle demande aux inconnus leur nom et la raison de leur appel, puis votre Mac sonne avec la réponse à l'écran (macOS 26, puce Apple). Elle prend aussi un message quand vous ne répondez pas.
- **Transcription en direct (Lina Pro) :** la conversation s'écrit à l'écran pendant l'appel, sur votre Mac (macOS 26, puce Apple).
- **Pas d'écho sur les haut-parleurs :** parlez sans casque, votre correspondant ne s'entend pas parler.
- **Appel en un clic :** les numéros de votre navigateur, de votre CRM ou de Contacts (liens `tel:`, `callto:`, `sip:`) appellent avec Lina.
- **Appels sortants maîtrisés :** n'autorisez que certains préfixes, ou interdisez-en (numéros surtaxés, international) ; les numéros d'urgence passent toujours.
- **Appels indésirables arrêtés :** liste noire de numéros et de préfixes, refus des appels masqués sur demande, numéros de démarchage et surtaxés signalés à partir des plans de numérotation publics, raccourci pour refuser sans quitter votre travail.
- **Une ligne qui dit pourquoi elle échoue :** l'assistant de connexion vérifie l'adresse du serveur, sa réponse et votre identification, et vous dit quoi changer. Des guides de réglage pour de nombreux opérateurs et standards sont sur le [site](https://lina-softphone.com/fr).
- **Messages texte** entre utilisateurs SIP du même opérateur ou standard (SIP MESSAGE), et voix HD avec G.722 et Opus.
- **Une sécurité vérifiable :** signalisation TLS et voix SRTP, avec un badge honnête qui n'affiche « chiffré » que si la voix l'est vraiment. En option, un chiffrement de bout en bout (ZRTP) dont votre opérateur n'a pas la clé, si votre correspondant a Lina, Linphone ou un autre logiciel qui parle ZRTP et si votre standard ou votre opérateur transmet la voix sans l'ouvrir.
- **Pensé pour le Mac :** barre des menus, notifications avec Répondre et Refuser, mode Ne pas déranger, raccourci global (⌃⌥Espace) pour répondre ou raccrocher, mises à jour automatiques.
- **Confidentiel :** ni compte ni télémétrie. Les mots de passe restent dans le trousseau macOS, tout le reste sur votre Mac.

### Gratuit et Pro

La version gratuite n'a pas de limite de durée et gère un compte SIP. Chaque nouvelle installation inclut **14 jours de Lina Pro**.

**Lina Pro, 29 € par utilisateur, achat unique** (mises à jour de la version majeure achetée comprises) :
enregistrement des appels, noms, photos et listes des Contacts du Mac, comptes SIP multiples, transfert supervisé, conférence à trois, transcription des appels enregistrés sur votre Mac, supervision des postes (BLF) avec interception d'appel, jusqu'à 30 appels simultanés, fiche du CRM à chaque appel, appels notés dans HubSpot ou Pipedrive, liste de destinations imposée par l'organisation (MDM), historique des 50 000 derniers appels avec export CSV, statistiques d'appels, horaires de disponibilité, notes d'appel et rappels, enregistrement automatique des appels, résumé de chaque appel enregistré rédigé sur votre Mac (macOS 26 ou ultérieur), annuaire d'équipe partagé depuis un fichier, et annuaire de l'entreprise (LDAP, Active Directory).

[Acheter Lina Pro](https://lina-softphone.com/fr#acheter)

## Configuration requise

- macOS 14 (Sonoma) ou plus récent, Mac Intel ou Apple Silicon.
- Un compte SIP chez un opérateur ou sur un standard.

## Installation

1. Téléchargez **`Lina.dmg`** depuis la [dernière version](https://github.com/Titi257/lina/releases/latest).
2. Ouvrez-le et glissez **Lina** dans **Applications**.
3. Lancez Lina, puis ajoutez votre compte SIP dans **Comptes**.

Ou avec [Homebrew](https://brew.sh) :

```sh
brew install --cask titi257/tap/lina
```

## Liens

- Site : [lina-softphone.com/fr](https://lina-softphone.com/fr)
- Politique de confidentialité : [lina-softphone.com/fr/confidentialite](https://lina-softphone.com/fr/confidentialite)
- Contrat de licence : [EULA.md](EULA.md)
- Support : contact@kevin-boileux.com

Ce dépôt sert uniquement à distribuer l'application. Lina est un logiciel propriétaire de KB Digital Services LLC.
