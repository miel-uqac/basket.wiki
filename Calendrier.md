## Calendrier de travail du projet

### Semaine 1 – Mise en route et cadrage du projet
**Objectif :** Poser les bases du projet et définir clairement le périmètre.

**Tâches :**
- Présentation et compréhension du sujet
- Analyse du besoin global
- Rédaction du cahier des charges
- Définition des objectifs et contraintes

**Livrables :**
- Cahier des charges initial validé
- Vision globale du projet

---

### Semaine 2 – Configuration du système embarqué
**Objectif :** Préparer l’environnement matériel et logiciel du Raspberry Pi.

**Tâches :**
- Installation et configuration du Raspberry Pi
- Mise en place du système d’exploitation
- Configuration réseau et accès distant
- Vérification du fonctionnement de la caméra

**Livrables :**
- Raspberry Pi opérationnel
- Caméra fonctionnelle et reconnue par le système

---

### Semaine 3 – Conception de la structure et positionnement de la caméra
**Objectif :** Définir précisément l’environnement physique du système.

**Tâches :**
- Calcul des dimensions de la structure
- Définition de la zone de capture
- Calcul du positionnement optimal de la caméra (hauteur, angle, FOV)
- Documentation des choix géométriques et techniques

**Livrables :**
- Schémas et dimensions de la structure
- Section documentée sur le positionnement de la caméra

---

### Semaine 4 – Installation physique et tests initiaux
**Objectif :** Mettre en place la structure réelle et valider la capture vidéo.

**Tâches :**
- Assemblage de la structure physique
- Fixation de la caméra
- Tests de capture vidéo en conditions réelles
- Ajustements mécaniques si nécessaire

**Livrables :**
- Structure montée

---

### Semaine 5 – Introduction au traitement d’image
**Objectif :** Comprendre et tester les bases de la détection d’objets.

**Tâches :**
- Découverte des principes de vision par ordinateur
- Tests de détection simples (formes, couleurs, zones)
- Analyse des performances sur Raspberry Pi

**Livrables :**
- Scripts de détection de base
- Analyse des limites techniques

---

### Semaine 6 – Mise en place du backend
**Objectif :** Préparer la gestion et le stockage des données.

**Tâches :**
- Conception de la base de données (MariaDB)
- Définition du schéma des scores et résultats
- Mise en place du backend de communication

**Livrables :**
- Base de données fonctionnelle
- Backend opérationnel

---

### Semaine 7 – Développement du site web
**Objectif :** Créer l’interface de visualisation du leaderboard.

**Tâches :**
- Mise en place du projet Next.js
- Intégration de Tailwind CSS
- Connexion à la base de données
- Authentification via Clerk (admin)

**Livrables :**
- Interface web fonctionnelle
- Leaderboard affiché dynamiquement

---

### Semaine 8 – Communication système embarqué ↔ web
**Objectif :** Relier la détection à la plateforme web.

**Tâches :**
- Envoi des résultats depuis le Raspberry Pi
- Réception et stockage côté backend
- Tests de mise à jour en temps réel

**Livrables :**
- Chaîne complète de communication validée

---

### Semaine 9 – Intégration de l’écran
**Objectif :** Afficher le leaderboard sur un écran dédié.

**Tâches :**
- Installation de l’écran
- Configuration de l’affichage automatique du site
- Tests de stabilité sur la durée

**Livrables :**
- Système d’affichage autonome fonctionnel

---

### Semaine 10 – Tests en conditions réelles
**Objectif :** Valider le système complet.

**Tâches :**
- Tests prolongés de détection
- Vérification de la fiabilité du leaderboard
- Identification des bugs et limites

**Livrables :**
- Rapport de tests
- Liste des corrections à effectuer

---

### Semaine 11 – Stabilisation et sécurité
**Objectif :** Rendre le prototype fiable et stable.

**Tâches :**
- Corrections logicielles
- Gestion des erreurs et cas limites
- Sécurisation minimale des données

**Livrables :**
- Prototype stable
- Documentation des mesures de sécurité

---

### Semaine 12 – Fonctionnalités optionnelles
**Objectif :** Explorer des améliorations si le temps le permet.

**Tâches :**
- Analyse des fonctionnalités optionnelles
- Implémentation expérimentale (si réaliste)
- Tests et ajustements

**Livrables :**
- Fonctionnalité optionnelle ou prototype logiciel

---

### Semaine 13 – Documentation finale
**Objectif :** Finaliser et structurer toute la documentation.

**Tâches :**
- Rédaction complète du Wiki
- Nettoyage et organisation du dépôt Git
- Préparation des livrables finaux

**Livrables :**
- Documentation complète
- Dépôt Git finalisé

---

### Semaine 14 – Bilan et perspectives
**Objectif :** Analyser le projet et proposer des évolutions.

**Tâches :**
- Bilan critique du projet
- Analyse des résultats obtenus
- Proposition d’améliorations futures

**Livrables :**
- Bilan final
- Section « Perspectives et améliorations futures »