Le site stocke les informations des parties dans des tables :

## Table `game`

| Champ   | Description  |
| ------- | ------------ |
| pk      | toujours 1   |
| id      | token actif  |
| last_id | ancien token |
| player  | joueur actif |

---

## États de la colonne "player"

```
player = null     → libre
player = user_id  → occupé
```

Donc par conséquent, 1 seul joueur global

---

## Flow complet

```
[Scan QR]
     ↓
/game?token=XXX
     ↓
check rolling id
     ↓
check game
     ↓
lock player
     ↓
play
     ↓
leave / kick / timeout
```

---

## Requête SQL pour mettre à jour le joueur

```
UPDATE game
SET player = user.id
```

---

## Requête SQL pour enlever le joueur d'une partie

```
UPDATE game
SET player = null
```

---

## Problème critique

```
❌ pas atomique → il y a une race condition possible mais complexe à résoudre
```

---

## Accès aux parties

```
/game?token=XXX
```

---

## Lecture token

```
via URLSearchParams
```

---

## Flow

```
1. check rolling id
2. check game existe
3. check player
4. lock si libre
```

---

## Cas de figures

| Cas          | Résultat |
| ------------ | -------- |
| pas de game  | redirect |
| player autre | refus    |
| player null  | lock     |
| player = moi | OK       |

---

## Récupération du score

```
SELECT users.score
```

---

## Quitter une partie

```
UPDATE game SET player = null
→ redirige vers le leaderboard
```

---

## Channel (pour le realtime de supabase)

```
"scores-live"
```

Recupère via postgres_changes

---

## Utilisation

| Page  | Usage         |
| ----- | ------------- |
| panel | suivre player |
| game  | sync état     |

---

# Schéma final

```
[PANEL]
   ↓
(token)
   ↓
[SUPABASE game]
   ↓
[QR]
   ↓
[USER]
   ↓
[GAME PAGE]
   ↓
(lock player)
   ↓
[PLAY]
   ↓
(score)
   ↓
(timeout / leave / kick)
   ↓
(reset)
```