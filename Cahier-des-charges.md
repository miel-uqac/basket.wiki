# Cahier des charges

## 1. Contexte du projet

Dans le cadre d’un projet académique et technique, ce travail vise à concevoir et réaliser un système de détection d’objets basé sur une caméra, intégré à une structure physique, et relié à une plateforme web affichant un classement (leaderboard) en temps réel.
Le projet couvre à la fois les aspects matériels (installation de la caméra, structure, écran) et logiciels (traitement d’image, backend, site web).

L’accent est mis sur la démarche de conception, l’expérimentation, l’intégration de plusieurs technologies et la documentation complète du système final.

---

## 2. Objectif général

L’objectif principal du projet est de concevoir, implémenter et documenter un prototype fonctionnel permettant :

* la capture vidéo d’une zone définie,
* la détection automatique d’objets dans cette zone,
* l’affichage et la mise à jour d’un classement via une interface web accessible sur un écran dédié.

---

## 3. Hypothèses de départ

Les hypothèses suivantes sont posées au début du projet :

* La caméra utilisée est compatible avec la plateforme embarquée (Raspberry Pi).
* La puissance de calcul disponible est suffisante pour effectuer la détection d’objets en conditions réelles.
* La structure physique peut être modifiée si nécessaire afin d’optimiser la capture et la reconnaissance.
* Les technologies web choisies sont adaptées à un usage local et/ou en réseau.
* Le projet est réalisé dans un cadre expérimental et académique.

---

## 4. Objectifs spécifiques

Les objectifs spécifiques du projet sont les suivants :

* Définir précisément la zone de capture et le positionnement optimal de la caméra.
* Installer et configurer la caméra sur la structure physique.
* Mettre en place un système de détection et de reconnaissance d’objets fiable.
* Concevoir une base de données permettant de stocker les résultats et scores.
* Développer un site web affichant un leaderboard clair et lisible.
* Intégrer un écran affichant en continu le site web.
* Assurer la communication entre le système embarqué et la plateforme web.
* Documenter l’ensemble de la démarche, des choix techniques et des tests réalisés.

---

## 5. Fonctionnalités obligatoires

Le prototype final doit inclure obligatoirement les fonctionnalités suivantes :

* Capture vidéo de la zone définie via la caméra.
* Détection automatique des objets présents dans la zone.
* Transmission des résultats vers un backend.
* Stockage des données dans une base de données.
* Affichage d’un leaderboard via une interface web.
* Mise à jour dynamique du classement.
* Affichage du site sur un écran dédié.

---

## 6. Fonctionnalités optionnelles (post-projet)

Les fonctionnalités suivantes sont considérées comme des améliorations possibles après la finalisation du projet de base :

* Ajout d’un système de tri automatique des objets détectés.
* Amélioration de la robustesse et de la stabilité de la structure physique.
* Optimisation des performances de détection.
* Ajout de statistiques avancées sur le leaderboard.
* Amélioration de l’interface utilisateur du site.

---

## 7. Utilisateurs visés

Le système est destiné à être utilisé par :

* des utilisateurs finaux non techniques, se limitant à la consultation du leaderboard,
* un administrateur technique pour la maintenance et l’évolution du système.

Aucune connaissance technique particulière n’est requise pour l’utilisation normale du système.

---

## 8. Contraintes du projet

Le projet doit respecter les contraintes suivantes :

* **Technologies** : Next.js, Tailwind CSS, MariaDB, Clerk (authentification).
* **Plateformes** : environnement Unix pour le système embarqué et web pour l’interface.
* **Matériel** : utilisation d’un Raspberry Pi et d’une caméra compatible.
* **Ressources** : budget et matériel limités.
* **Temps** : projet réalisé dans un délai imposé par le cadre académique.
* **Complexité** : solutions adaptées à un prototype fonctionnel et expérimental.

---

## 9. Sécurité et précautions

Le projet étant un prototype expérimental, aucune certification industrielle n’est visée.
Des précautions de base seront néanmoins appliquées :

* fixation sécurisée de la caméra et de l’écran,
* gestion correcte de l’alimentation électrique,
* protection minimale des données stockées,
* prévention des comportements instables du système en cas d’erreur.

---

## 10. Hors-périmètre du projet

Les éléments suivants ne font pas partie du périmètre du projet :

* Industrialisation ou commercialisation du système.
* Reconnaissance avancée basée sur des modèles complexes ou cloud.
* Application mobile dédiée.
* Optimisation extrême des performances ou de la consommation énergétique.
* Production en série du dispositif.

---

## 11. Critères de réussite

Le projet sera considéré comme réussi si :

* la caméra capture correctement la zone définie,
* les objets sont détectés de manière fiable,
* les données sont correctement transmises et stockées,
* le leaderboard s’affiche et se met à jour correctement,
* le système fonctionne de manière stable en conditions réelles,
* la documentation est claire, complète et structurée,
* les objectifs initiaux ont été atteints ou ajustés de manière justifiée.

---

## 12. Livrables attendus

Les livrables du projet sont :

* Les modèles 3D et plans d’installation de la caméra.
* Le code source du site web.
* Le code du projet embarqué sur le Raspberry Pi.
* La documentation complète du projet.
* Le dépôt Git regroupant l’ensemble du travail.

---

## 13. Suivi du projet

Le suivi du projet sera assuré via :

* un dépôt Git (issues, projects, historique),
* un espace de communication dédié (Discord).

---

## 14. Évolution du cahier des charges

Ce cahier des charges constitue une base initiale.
Il pourra évoluer au cours du projet afin de tenir compte des contraintes rencontrées, des choix techniques et des apprentissages réalisés, tout en respectant les objectifs principaux définis.
