## Vue d'ensemble

Le site repose sur une architecture entièrement côté client. Il n'y a aucun serveur Node.js ou API custom : tout passe directement par [Supabase](https://supabase.com/docs), qui fournit l'authentification, la base de données PostgreSQL et les mises à jour en temps réel.

```
[ Navigateur (Next.js statique) ]
              │
              ▼
        [ Supabase ]
         ├── Auth        → gestion des sessions utilisateur
         ├── Database    → tables SQL (schéma "basket")
         └── Realtime    → mises à jour en temps réel via WebSocket
```

Cette architecture est une contrainte directe de l'hébergement sur GitHub Pages, qui ne supporte que du contenu statique (pas de serveur). Pour plus de détails sur ce choix, voir la page [Réalisation du site](Réalisation-du-site).

## Variables d'environnement

Toute la configuration du site se fait via le fichier `.env` à la racine du projet. Ce fichier est nécessaire pour que le site fonctionne — sans lui, aucune connexion à Supabase n'est possible.

| Variable | Description |
| --- | --- |
| `NEXT_PUBLIC_SUPABASE_URL` | URL du projet Supabase |
| `NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY` | Clé publique Supabase pour l'accès à l'API |
| `NEXT_PUBLIC_PROJECT_URL` | URL de déploiement du site (utilisée pour les QR codes et les redirections) |
| `NEXT_PUBLIC_ADMIN` | UUID du compte Supabase qui a accès au panneau administrateur |
| `NEXT_PUBLIC_PROJECT_VERSION` | Numéro de version affiché dans la barre du bas (cosmétique) |
| `NEXT_PUBLIC_GAME_REFRESH` | Délai en secondes avant régénération automatique du QR code si aucun joueur n'est actif (par défaut : 300 secondes) |
| `NEXT_PUBLIC_IDLE_REFRESH` | Délai en secondes avant qu'un joueur inactif soit expulsé de la partie (par défaut : 180 secondes) |

Toutes ces variables sont préfixées `NEXT_PUBLIC_` car elles doivent être accessibles côté client. Dans un site Next.js statique, les variables sans ce préfixe ne sont pas exposées au navigateur.

## Client Supabase

Le client Supabase est créé via la fonction `getClient()` dans `lib/uqac-lib.ts`. Cette fonction est appelée au début de chaque page ou composant qui a besoin d'accéder aux données. Elle force l'utilisation du schéma SQL `basket` (les tables sont toutes dans ce schéma, pas dans le schéma public par défaut).

```ts
// lib/uqac-lib.ts
export function getClient() {
    return createClient(SUPABASE_URL, SUPABASE_KEY, {
        db: { schema: "basket" }
    })
}
```

## Schéma de base de données

Toutes les tables sont dans le schéma `basket` de Supabase. Les deux tables principales sont :

**`users`** — une ligne par utilisateur inscrit sur le site.

| Colonne | Type | Description |
| --- | --- | --- |
| `user_id` | uuid | Identifiant Supabase Auth de l'utilisateur |
| `username` | text | Nom d'affichage |
| `score` | int | Score total (incrémenté par le panneau admin) |

**`game`** — contient toujours exactement une ligne (`pk = 1`), représentant la partie en cours.

| Colonne | Type | Description |
| --- | --- | --- |
| `pk` | int | Toujours `1` (clé primaire fixe, une seule ligne) |
| `id` | uuid | Token actif du QR code actuel |
| `last_id` | uuid | Ancien token (conservé pour gérer les scans en transition) |
| `player` | uuid | UUID du joueur actuellement en partie, ou `null` si libre |

Pour qu'un nouveau schéma ou une nouvelle table soit accessible via l'API Supabase, il faut exécuter le script de permissions décrit dans la page [Backend](Backend).
