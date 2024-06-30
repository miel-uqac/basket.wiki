# Architecture du Projet

## Vue d'Ensemble

Le projet TRUQAC utilise Firebase pour gérer le backend, offrant une solution complète pour l'authentification, la base de données et l'hébergement. Les composants principaux sont :

- **Frontend** : Développé avec Javascript, Node.js.
- **Backend** : Fonctionnalités gérées par Firebase.

## Diagramme de flux

### Partie inscription 1/2
![Diagramme de flux Inscription1](https://github.com/miel-uqac/basket/assets/121887279/afd21430-3660-4585-a31e-03f4bac56aa2)

### Partie inscription 2/2
![Diagramme de flux Inscription2](https://github.com/miel-uqac/basket/assets/121887279/9c88e87e-6569-457a-8bde-511e3c2c711a)

### Partie mot de passe oublié 1/2
![Diagramme de flux mdp1](https://github.com/miel-uqac/basket/assets/121887279/8798f2d0-493b-4f38-85fa-6a013dbca209)

### Partie mot de passe oublié 2/2
![Diagramme de flux mdp2](https://github.com/miel-uqac/basket/assets/121887279/c5ecd5bf-41ef-4ff3-9388-22c9b1411934)

### Partie connexion
![Diagramme de flux connexion](https://github.com/miel-uqac/basket/assets/121887279/f5440fe2-8c47-4e0a-bfcb-d422ebbd8f8a)

### Partie compte non vérifié
![Diagramme de flux compte non vérifié](https://github.com/miel-uqac/basket/assets/121887279/a3bf823b-44c5-415e-89b6-5023021980fe)


### Partie application 1/2
![Diagramme de flux application1](https://github.com/miel-uqac/basket/assets/121887279/239cc322-d4ff-4ac7-9cb4-4403c5c1f3d0)

### Partie application 2/2
![Diagramme de flux application2](https://github.com/miel-uqac/basket/assets/121887279/bae89852-00f8-4aec-bda6-2fbf5c079fbf)


## Composants

### Frontend

- **Technologie** : JavaScript, Node.js
- **Fonctionnalités** :
  - Interface utilisateur réactive.

### Backend

- **Technologie** : Firebase
- **Services utilisés** :
  - **Firebase Auth** : Pour la gestion des utilisateurs


## Déploiement

- **Outils** : Firebase Hosting
- **Processus** :
  - Déploiement du frontend avec `firebase deploy`
  - Hébergement via Firebase

## Dossiers du projet
### Frontend
- **public/index.html** : Page principale de l'application (connexion).  
- **public/404.html** :  Page d'erreur pour gérer les erreurs de type 404 (page non trouvée) sur Firebase Hosting. 
- **public/styles** : Répertoire pour les fichiers CSS pour le style des diverses pages de l'application.
- **public/images/** : Répertoire pour les images utilisées dans l'application.
- **public/auth/** : Répertoire pour les pages HTML utilisées qui sont liées à l'authentification de l'utilisateur (connexion, inscription ...).
- **public/app/** : Répertoire pour les pages HTML utilisées qui sont liées à l'application après l'authentification de l'utilisateur (profil, leaderboard).
- **public/build/** : Répertoire pour les script JavaScript provenant de (javascript/app.js/haché) afin de rendre le code client le moins lisible grâce à webpack.

### Backend
- **firebase.json** : Configuration Firebase pour le déploiement et l'hébergement.
- **.firebaserc** : Configuration du projets Firebase.
- **javascript/** : Répertoire pour les scripts JavaScript pour gérer le backend (Authentification, UI, Page). 
- **javascript/index.js** : Script JavaScript principal pour gérer l'interactivité de l'application (main). Structure de base de l'application. Sert principalement à savoir sur quelle page l'on se trouve et à initier la configuration Firebase. (Voir documentation)
- **package.json** : Fichier qui définit les dépendances du projet et contient des scripts pour automatiser les tâches de build, de déploiement et de gestion des environnements de développement.
- **webpack.config.js** : Fichier de configuration pour Webpack, spécifiant comment les fichiers JavaScript doivent être compilés et optimisés pour le déploiement.
- **package-lock.json** : Fichier généré par "npm" qui contient la version exacte de chaque dépendance installée. Il assure la reproductibilité des installations sur différentes machines et environnements de développement.
- **database.rules.json** :  Fichier de règles de sécurité pour Firebase Realtime Database. Définit les règles d'accès et de validation des données.
- **.github/workflows/firebase-hosting-merge.yml** : Fichier de configuration YAML pour GitHub Actions, généré automatiquement par Firebase CLI. Ce fichier déclare un workflow qui déclenche le déploiement vers Firebase Hosting lorsque des modifications sont fusionnées dans la branche (phase_test). Il utilise "npm" pour installer les dépendances et exécuter la construction en mode production avant le déploiement.
- **.github/workflows/firebase-hosting-pull-request.yml** : Fichier de configuration YAML pour GitHub Actions généré automatiquement par Firebase CLI. Ce workflow est déclenché lorsqu'une pull request est ouverte. Il installe les dépendances via "npm", exécute la construction en mode production, puis déploie l'application sur Firebase Hosting pour prévisualisation. Il utilise des secrets GitHub pour l'authentification et la configuration du compte de service Firebase.