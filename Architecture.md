# Architecture du Projet

## Vue d'Ensemble

Le projet TRUQAC utilise Firebase pour gérer le backend, offrant une solution complète pour l'authentification, la base de données et l'hébergement. Les composants principaux sont :

- **Frontend** : Développé avec Javascript.
- **Backend** : Fonctionnalités gérées par Firebase.

## Diagramme d'Architecture

![Diagramme d'Architecture](url_vers_le_diagramme)

## Composants

### Frontend

- **Technologie** : JavaScript
- **Fonctionnalités** :
  - Interface utilisateur réactive.

### Backend

- **Technologie** : Firebase
- **Services Utilisés** :
  - **Firebase Auth** : Pour la gestion des utilisateurs


## Déploiement

- **Outils** : Firebase Hosting
- **Processus** :
  - Déploiement du frontend avec `firebase deploy`
  - Hébergement via Firebase

## Fichiers du Projet
### Frontend
- index.html : Fichier principal HTML, structure de base de l'application.
- styles.css : Fichier CSS pour le style de l'application.
- app.js : Script JavaScript principal pour gérer l'interactivité de l'application.
- components/ : Répertoire contenant des composants réutilisables de l'interface utilisateur.
- images/ : Répertoire pour les images utilisées dans l'application.
### Backend
- firebase.json : Configuration Firebase pour le déploiement et l'hébergement.
- .firebaserc : Configuration des projets Firebase.
- functions/ : Répertoire contenant les fonctions cloud pour gérer les opérations backend.
- index.js : Point d'entrée pour les fonctions cloud.
- package.json : Dépendances et scripts pour les fonctions cloud
