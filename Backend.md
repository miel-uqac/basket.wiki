Initialement, le backend devait être réalisé avec **Firebase**, une plateforme proposée par Google permettant de gérer l’authentification, les bases de données et l’hébergement côté serveur.

Cependant, plusieurs problèmes sont apparus :
- Une évolution des **tarifs**, rendant la solution moins intéressante.
- Une utilisation jugée **complexe** pour certains besoins spécifiques.

Le projet a donc été migré vers **Supabase**.

## Pourquoi Supabase

**Supabase** est une alternative open-source à Firebase qui repose sur une base de données **SQL (PostgreSQL)**, contrairement à Firebase qui utilise principalement du NoSQL.

Les avantages principaux dans ce projet :

- **Base de données SQL** : plus structurée et adaptée aux relations complexes.
- **Authentification intégrée** : gestion simple des utilisateurs (inscription, connexion, sessions).
- **Fonctionnalités backend complètes** : API auto-générée, gestion des rôles, sécurité.

## Gestion de l'authentification

Un besoin spécifique du projet est de **limiter l'accès aux utilisateurs possédant une adresse email de l’UQAC**.

Pour cela, Supabase permet d’ajouter une logique personnalisée via des **hooks d’authentification**.

### Edge Functions

Les **Edge Functions** sont des fonctions backend exécutées côté serveur, généralement proches de l’utilisateur (edge), ce qui permet une exécution rapide.

Dans ce projet :
- Une **Edge Function** est appelée lors du processus de connexion.
- Cette fonction agit comme un **hook** (point d’entrée personnalisé).
- Elle vérifie que l’email de l’utilisateur correspond bien au domaine autorisé (ex: `@uqac.ca`).

Si la condition n’est pas respectée :
- La connexion est refusée.

## Résumé

- Migration de **Firebase** vers **Supabase** pour des raisons de coût et de simplicité.
- Utilisation de **PostgreSQL** pour une base de données relationnelle.
- Mise en place d’un système d’authentification avec restriction par domaine email.
- Utilisation d’**Edge Functions** pour ajouter une logique personnalisée côté serveur lors du login.