Le projet utilise des QR codes pour rejoindre les parties.

## Format

```
[PROJECT_URL]/game?token=[UUID]
```

Le QR code encode une URL complète vers la page `/game` avec un **token unique**.

* permet un accès direct ou via l'UI du site
* évite toute dépendance à un état local (tout vient du token)

---

## Génération

```
crypto.randomUUID()
```

Chaque token est :

* unique (évite collisions)
* imprévisible (empêche guess)
* temporaire (change régulièrement - voir le fonctionnement des parties & page admin)

---

## Pourquoi un token ?

Le token représente **une session de jeu active**.

```
1 token = 1 session = 1 joueur max
```

Il sert à :

* identifier la partie active
* empêcher plusieurs joueurs de rejoindre en même temps
* synchroniser tous les clients sur la même session

---

## Rolling ID (problème résolu)

### Problème

Quand le QR change :

```
ancien QR → encore scanné
nouveau QR → déjà affiché
```

sans solution :

```
scan → token invalide → erreur
```

---

### Solution : double token

### DB

```
id       = token actuel (valide)
last_id  = ancien token (encore accepté temporairement)
```

permet une **tolérance pendant la transition**, évite :

* erreurs utilisateur
* scans “pile au mauvais moment”

---

## Redirection

```
SELECT id WHERE last_id = token
→ redirect vers nouveau token
```

si un utilisateur utilise un ancien QR :

1. on détecte que c’est un `last_id`
2. on récupère le nouveau `id`
3. on redirige automatiquement

```
ancien QR scanné
    ↓
match last_id
    ↓
redirect vers nouveau token
    ↓
expérience transparente
```

l’utilisateur ne voit jamais l’erreur

---

## Cycle de vie d’un token

```
[génération]
    ↓
devient id (actif)
    ↓
remplacé par nouveau token
    ↓
devient last_id (fallback)
    ↓
supprimé au cycle suivant
```

Note : si la page du panneau admin est rafraichie (la page est celle qui gère les tokens) alors tout est réinitalisé à un état vide avec un token et aucun fallback (jusqu'au prochain changement de token)

