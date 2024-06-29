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

## Dossiers du Projet
### Frontend
- **index.html** : Page principal de l'application (connexion).  
- **404.html** :  Page d'erreur pour gérer les erreurs de type 404 (page non trouvée) sur Firebase Hosting. 
- **public/styles** : Répertoire pour les fichiers CSS pour le style des divers page de l'application.
- **images/** : Répertoire pour les images utilisées dans l'application.
- **auth/** : Répertoire pour les pages HTML utilisées qui sont lié à l'authentification de l'utilisateur (connexion, inscription ...).
- **app/** : Répertoire pour les pages HTML utilisées qui sont lié à l'application après l'authentification de l'utilisateur (profil, leaderboard).
- **build/** : Répertoire pour les script JavaScript provenant de (javascript/app.js/haché) afin de rendre le code client le moins lisible grâce à webpack.

### Backend
- **firebase.json** : Configuration Firebase pour le déploiement et l'hébergement.
- **.firebaserc** : Configuration du projets Firebase.
- **javascript/** : Répertoire pour les script JavaScript pour gérer le backend (Authentification, UI, Page). 
- **javascript/index.js** : Script JavaScript principal pour gérer l'interactivité de l'application (main). Structure de base de l'application. Sert principalement à savoir sur qu'elle page l'on se trouve et à initié la configuration Firebase. (Voir documentation)
- **package.json** : Fichier qui définit les dépendances du projet et contient des scripts pour automatiser les tâches de build, de déploiement et de gestion des environnements de développement.
- **webpack.config.js** : Fichier de configuration pour Webpack, spécifiant comment les fichiers JavaScript doivent être compilés et optimisés pour le déploiement.
- **package-lock.json** : Fichier généré par "npm" qui contient la version exacte de chaque dépendance installée. Il assure la reproductibilité des installations sur différentes machines et environnements de développement.
- **database.rules.json** :  Fichier de règles de sécurité pour Firebase Realtime Database. Définit les règles d'accès et de validation des données.

