# Axes d'Amélioration

## Introduction

Cette page identifie les principaux domaines où des améliorations peuvent être apportées pour optimiser le projet TRUQAC.

## 1. Sécurité

### Problème

Toutes les vérifications, y compris les regex pour les emails et les mots de passe, sont effectuées côté client, ce qui peut compromettre la sécurité.

### Suggestions

- Effectuer les validations critiques côté serveur pour éviter les manipulations côté client.
- Utiliser des bibliothèques de validation robustes côté serveur pour les emails et les mots de passe.
- Mettre en place des critères de sécurité solides pour les mots de passe, tels que la longueur minimale, l'utilisation de caractères spéciaux, et des vérifications de force.
- Assurer le chiffrement des communications entre le client et le serveur pour protéger les données sensibles.


## 2. Maintenabilité

### Problème

Le code peut devenir difficile à maintenir avec le temps, surtout si les validations et les vérifications de sécurité sont dispersées entre le client et le serveur.

### Suggestions

- Centraliser les logiques de validation et de sécurité côté serveur.
- Documenter les fonctions critiques et les modules pour une meilleure compréhension par l'équipe de développement.
- Mettre en place des tests automatisés pour les validations de sécurité et les fonctionnalités critiques afin de garantir leur bon fonctionnement après chaque mise à jour.

## Conclusion

En apportant ces améliorations, le projet TRUQAC pourra non seulement améliorer sa performance et sa sécurité, mais également offrir une meilleure expérience utilisateur et une maintenabilité accrue du code.