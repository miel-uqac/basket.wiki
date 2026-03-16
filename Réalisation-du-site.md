La réalisation du site a d'abord commencé avec une approche statique utilisant des fichiers **HTML, CSS et JavaScript** simples, puisque le site est hébergé sur **GitHub Pages**, qui ne supporte que du contenu statique.

Cependant, cette approche s'est révélée trop coûteuse en temps pour le développement et la maintenance. Le projet a donc été recommencé en utilisant **Next.js**, un framework basé sur **React**.

L'avantage de Next.js est que, bien que React puisse utiliser des composants côté serveur et côté client, il est possible de **générer un site entièrement statique** si aucun composant n'utilise de fonctionnalités serveur. C'est précisément l'objectif de ce projet afin de rester compatible avec l'hébergement sur GitHub Pages.

## Déploiement

Une **pipeline de déploiement continu (CD)** a ensuite été mise en place.  
À chaque commit, cette pipeline :

1. Compile le projet **Next.js** en site statique.
2. Déploie automatiquement le résultat sur **GitHub Pages**.

Cela permet de ne plus avoir à gérer manuellement le déploiement et de se concentrer uniquement sur le développement du site.

## Développement local

Pour travailler sur le site en local :

1. Cloner le dépôt sur la branche appropriée.
2. Installer les dépendances :

```bash
npm install
npm run dev
```