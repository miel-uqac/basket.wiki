# Prise en Main

## Prérequis

Avant de commencer, assurez-vous d'avoir les éléments suivants installés :

- [Git](https://git-scm.com/book/)
- [Window PowerShell (facultative)](https://learn.microsoft.com/fr-fr/powershell/)
- [npm/Node.js](https://nodejs.org/fr)
- [Java22](https://www.oracle.com/java/technologies/downloads/?er=221886#jdk22)
## Installation

Pour installer le projet, suivez ces étapes :

```bash
# Clonez le dépôt
git clone https://github.com/miel-uqac/basket.git

# Accédez au répertoire du projet
cd basket

# (facultative) pour accéder à la branche contenant le projet test, branche main étant le projet en production 
git checkout phase_test

# Installez les dépendances.
npm install

# Installez Firebase.
 npm install -g firebase-tools

# Si erreur de firebase (scripts est désactivée sur ce système)
Set-ExecutionPolicy RemoteSigned # Dire Oui

firebase login 

Set-ExecutionPolicy Restricted # Dire Oui





```
## Commandes npm

Dans ce projet, plusieurs scripts npm sont disponibles pour faciliter le développement et le déploiement. Voici une description des principales commandes :

### `npm run build:dev`
Cette commande exécute Webpack en mode développement. Elle utilise la configuration de Webpack définie pour l'environnement de développement, ce qui inclut des options comme la génération de cartes de source pour un débogage facilité.

webpack --env development

### `npm run build:prod`
Cette commande exécute Webpack en mode production. Elle utilise la configuration de Webpack définie pour l'environnement de production, incluant l'optimisation et la minimisation du code pour une meilleure performance.

webpack --env production

### `npm run start-emulators`
Cette commande construit le projet en mode développement puis démarre les émulateurs Firebase. Elle est utile pour tester localement les fonctionnalités de Firebase sans déployer sur un environnement de production.

npm run build:dev && firebase emulators:start

### `npm run start-prod`
Cette commande construit le projet en mode production puis déploie le site sur un canal de prévisualisation de Firebase Hosting, avec une expiration automatique au bout d'une heure. Cela permet de tester les modifications en conditions quasi-réelles avant un déploiement complet.

npm run build:prod && firebase hosting:channel:deploy preview --expires 1h

### `npm run start-deploy`
Cette commande construit le projet en mode production puis déploie le site sur Firebase Hosting. Elle est utilisée pour déployer la version finale et stable du projet en production.

npm run build:prod && firebase deploy --only hosting

## GitHub Actions

### Workflows Définis

#### 1. Déploiement sur la branche `phase_test` lors d'un push

Ce workflow déploie automatiquement le projet sur Firebase Hosting chaque fois qu'un push est effectué sur la branche `phase_test`.

#### 2. Prévisualisation du déploiement sur chaque Pull Request

Ce workflow déploie une version de prévisualisation du projet sur Firebase Hosting à chaque fois qu'une Pull Request est créée.
