# Sécurité et axes d'amélioration

## État actuel

Le site ne dispose d'aucune sécurité côté serveur. Toutes les requêtes à la base de données sont effectuées directement depuis le navigateur de l'utilisateur, sans validation ni autorisation côté Supabase. C'est une contrainte imposée par l'hébergement sur GitHub Pages, qui ne permet pas d'exécuter du code serveur.

Les opérations suivantes sont donc accessibles à n'importe quel utilisateur connecté, y compris en dehors de l'interface du site (via des requêtes directes à l'API Supabase) :

- Modifier le score de n'importe quel utilisateur (`UPDATE users.score`).
- Prendre le contrôle d'une partie (`UPDATE game.player`).
- Supprimer ou recréer la ligne de partie (`DELETE / INSERT game`).

La protection du panneau admin est uniquement visuelle (voir [Authentification](Authentification)).

## Améliorations critiques

**Row Level Security (RLS)** — Supabase permet de définir des règles d'accès directement au niveau de la base de données, en fonction du JWT de l'utilisateur connecté. Activer le RLS sur les tables `users` et `game` permettrait de garantir que les modifications ne sont possibles que dans les cas légitimes (par exemple : un utilisateur ne peut modifier que son propre score, et seulement via une fonction Supabase validée). La documentation officielle est disponible ici : https://supabase.com/docs/guides/database/postgres/row-level-security

**Mise à jour du score via une fonction Supabase** — Plutôt que de lire le score puis de l'écrire depuis le client (ce qui crée une fenêtre de vulnérabilité), il serait préférable de déléguer cette logique à une [Database Function](https://supabase.com/docs/guides/database/functions) PostgreSQL qui incrémente le score de manière atomique et sécurisée.

**Remplacement du DELETE/INSERT par un UPDATE** — La fonction `updateToken()` supprime et recrée la ligne de partie à chaque renouvellement. Un simple `UPDATE` serait plus robuste et moins susceptible de créer des états incohérents.

## Améliorations importantes

**Protection du panneau admin côté base de données** — Actuellement, rien n'empêche un utilisateur non-admin d'écrire directement dans la table `game` via l'API. Une règle RLS sur cette table résoudrait ce problème.

## Améliorations optionnelles

**Historique des parties** — La table `game` ne conserve aucune trace des parties passées. Ajouter une table d'historique permettrait d'afficher des statistiques par session, le nombre de parties jouées, etc.

**Logs** — Aucun log n'est actuellement conservé, ce qui rend difficile le diagnostic des problèmes en production.
