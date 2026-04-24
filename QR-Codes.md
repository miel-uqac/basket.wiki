## Rôle des QR codes

Les QR codes sont le point d'entrée pour rejoindre une partie. Chaque QR code encode une URL complète vers la page `/game` avec un token unique :

```
https://[PROJECT_URL]/game?token=[UUID]
```

Ce mécanisme permet d'accéder à la partie directement depuis la caméra du téléphone, sans passer par l'interface du site. Tout l'état de la partie vient du token contenu dans l'URL — il n'y a pas de dépendance à un état local ou à des cookies.

## Génération du token

Chaque token est un UUID v4 généré avec l'API native du navigateur :

```ts
const uuid = window.crypto.randomUUID()
```

Un UUID est unique (les collisions sont statistiquement impossibles), imprévisible (impossible à deviner par brute force), et temporaire (il est remplacé régulièrement par le panneau admin). Voir la page [Panneau admin](Panneau-Admin) pour le mécanisme de renouvellement.

## Lecture du QR code

La page `/qr` utilise la caméra arrière du téléphone pour lire les QR codes en continu. Les images de la caméra sont dessinées dans un canvas HTML invisible, puis analysées trame par trame avec la bibliothèque [jsQR](https://github.com/cozmo/jsQR).

Quand un QR code est détecté, la fonction `checkQrData()` (définie dans `lib/uqac-lib.ts`) vérifie que l'URL encodée correspond bien au format attendu avant d'extraire le token :

```ts
export function checkQrData(data: string) {
    if (data.startsWith(`${process.env.NEXT_PUBLIC_PROJECT_URL}/game?token=`)) {
        return data.split("token=")[1]
    }
    return ""
}
```

Si le token est valide, l'utilisateur est automatiquement redirigé vers `/game?token=...`.

## Système de rolling ID (double token)

### Problème

Quand le panneau admin renouvelle le QR code, il peut y avoir un court instant où l'ancien QR code est encore à l'écran (ou vient d'être scanné) alors que la base de données contient déjà le nouveau token. Sans mécanisme de transition, ce scan produirait une erreur "partie introuvable".

### Solution

La table `game` conserve toujours deux tokens en parallèle :

- `id` : le token actif, encodé dans le QR code affiché en ce moment.
- `last_id` : l'ancien token, conservé pendant un cycle pour tolérer les scans en retard.

Quand un utilisateur arrive sur `/game?token=XXX` et que ce token correspond au `last_id` (et non au `id` actif), le site le redirige automatiquement vers le nouveau token :

```
Scan de l'ancien QR code
         │
         ▼
  match sur last_id
         │
         ▼
  récupération du nouveau id
         │
         ▼
  redirection transparente vers /game?token=[nouveau id]
```

L'utilisateur ne voit jamais d'erreur — la transition est invisible.

## Cycle de vie d'un token

```
Génération du token (panneau admin)
         │
         ▼
    devient "id" (token actif, affiché dans le QR)
         │
         ▼
    renouvellement (nouveau token généré)
         │
         ▼
    devient "last_id" (fallback pendant un cycle)
         │
         ▼
    supprimé au cycle suivant
```

**Note :** si la page du panneau admin est rafraîchie manuellement, la table `game` est réinitialisée avec un nouveau token et aucun `last_id`. Il n'y aura pas de fallback avant le prochain renouvellement automatique.
