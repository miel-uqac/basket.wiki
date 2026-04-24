# Fonctionnement des parties

## Structure de la table `game`

La table `game` contient toujours exactement une ligne, identifiée par `pk = 1`. Elle représente l'état global de la partie en cours.

| Colonne | Description |
| --- | --- |
| `pk` | Toujours `1` (clé primaire fixe) |
| `id` | Token actif du QR code actuel |
| `last_id` | Ancien token (pour la transition, voir [QR Codes](https://github.com/miel-uqac/basket/wiki/QR-Codes)) |
| `player` | UUID du joueur actuellement en partie, ou `null` si la borne est libre |

La valeur de `player` détermine à tout instant l'état de la borne :

- `player = null` → la borne est libre, n'importe qui peut rejoindre.
- `player = [user_id]` → une partie est en cours avec ce joueur, personne d'autre ne peut rejoindre.

Le système ne supporte qu'un seul joueur actif à la fois, ce qui correspond au cas d'usage réel (une seule borne physique).

## Flux complet d'une partie

```
Scan du QR code
       │
       ▼
/game?token=[UUID]
       │
       ▼
Vérification du rolling ID
(si le token est un last_id, redirection vers le nouveau token)
       │
       ▼
Vérification que la partie existe en base
(si non → alerte + redirection vers /qr)
       │
       ▼
Vérification de player
       │
  ┌────┴──────────────────┐
  │                       │
player = null         player = moi
  │                       │
  ▼                       ▼
Verrouillage          Affichage direct
(UPDATE player = moi)  de la page de jeu
  │
  ▼
Affichage de la page de jeu
  │
  ▼
Fin de partie (quitter / kick / timeout)
  │
  ▼
UPDATE player = null → redirection vers /leaderboard
```

Si `player` est occupé par quelqu'un d'autre, la tentative de rejoindre est refusée et l'utilisateur est renvoyé vers `/qr`.

## Mises à jour en temps réel

La page `/game` et le panneau admin s'abonnent tous les deux aux changements de la table `game` via [Supabase Realtime](https://supabase.com/docs/guides/realtime). Cela permet de détecter instantanément les événements suivants sans avoir à rafraîchir la page :

- Un joueur rejoint ou quitte la partie.
- Le panneau admin renouvelle le token (kick).
- Le score d'un utilisateur est mis à jour.

Le channel utilisé s'appelle `scores-live` et écoute les changements PostgreSQL (`postgres_changes`) sur le schéma `basket`.

```ts
const channel = client.channel("scores-live")
    .on("postgres_changes", { event: "*", schema: "basket", table: "game" }, () => fetchData())
    .subscribe()
```

## Problème connu : race condition

Le verrouillage du joueur n'est pas atomique. Deux utilisateurs qui scannent le QR code exactement au même moment pourraient théoriquement tous les deux lire `player = null` avant que l'un d'eux ait eu le temps d'écrire son `user_id`. Dans ce cas, les deux penseraient qu'ils ont rejoint la partie.

Ce cas est difficile à provoquer en pratique (il faut un timing quasi parfait), mais il reste une limite connue de l'implémentation actuelle. La solution propre serait de remplacer le `UPDATE` direct par une [fonction PostgreSQL](https://supabase.com/docs/guides/database/functions) avec verrouillage transactionnel côté Supabase, ce qui n'est pas encore implémenté.
