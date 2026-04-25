## Accès

Le panneau est conçu pour être affiché sur l'écran de la borne (Raspberry Pi) et non sur un téléphone.

Le panneau admin est accessible à l'adresse `/panel`. Il est protégé par `useAuth()`, qui vérifie à la fois que l'utilisateur est connecté et que son UUID correspond à `NEXT_PUBLIC_ADMIN` dans le fichier `.env`. Toute autre tentative d'accès est redirigée vers `/login`.

## Rôle du panneau

Le panneau remplit plusieurs fonctions en parallèle :

- Générer et afficher le QR code permettant aux joueurs de rejoindre la partie.
- Suivre en temps réel quel joueur est actuellement en jeu.
- Afficher les statistiques du joueur actif et le classement général.
- Attribuer des points au joueur actif (+10 par action).
- Expulser manuellement un joueur.
- Expulser automatiquement un joueur inactif après un certain délai.

## Gestion du token (QR code)

La fonction `updateToken()` génère un nouveau token et met à jour la table `game` en base :

```ts
const uuid = window.crypto.randomUUID()

await client.from("game").delete().eq("pk", 1)
await client.from("game").insert([{ pk: 1, id: uuid, last_id: ancienToken }])
```

L'ancien token est conservé en tant que `last_id` pour permettre la transition (voir [QR Codes](QR-Codes)).

Le panneau renouvelle automatiquement le token toutes les N secondes (valeur de `NEXT_PUBLIC_GAME_REFRESH`) si aucun joueur n'est en cours de partie. Quand un joueur est actif, le compte à rebours est mis en pause et réinitialisé — le token ne change pas pendant une partie.

## Expulsion pour inactivité

Un deuxième compteur tourne en parallèle et décompte le temps d'inactivité du joueur. Si le joueur ne marque aucun point pendant `NEXT_PUBLIC_IDLE_REFRESH` secondes, la fonction `kickPlayer()` est appelée automatiquement. Chaque attribution de points (`+10`) réinitialise ce compteur.

## Attribuer des points

Le bouton `+10` dans le panneau appelle la fonction `update()`, qui récupère le score actuel du joueur en base et l'incrémente de 10 :

```ts
const { data } = await client.from("users").select("score").eq("user_id", currentPlayer).single()
await client.from("users").update({ score: data.score + 10 }).eq("user_id", currentPlayer)
```

Cette fonction est destinée à être déclenchée depuis le script Python de détection des paniers, qui peut appeler n'importe quel endpoint ou simuler un clic. Le panneau web sert d'interface entre la logique physique et la base de données.

## Expulsion manuelle (kick)

Le bouton "kick player" appelle `kickPlayer()`, qui elle-même appelle `updateToken()` deux fois de suite. Ce double appel est un contournement à un comportement irrégulier de Supabase Realtime : un appel unique ne se propage pas toujours correctement sur les deux clients (panneau et téléphone du joueur). Le double appel force la synchronisation, mais peut générer deux popups côté joueur dans certains cas.

## Temps réel

Le panneau s'abonne aux changements de la table `game` via Supabase Realtime pour détecter immédiatement quand un joueur rejoint ou quitte la partie, et mettre à jour l'affichage en conséquence.
