## Table `game`

| Champ   | Description  |
| ------- | ------------ |
| pk      | toujours 1   |
| id      | token actif  |
| last_id | ancien token |
| player  | joueur actif |

---

## États

```
player = null     → libre
player = user_id  → occupé
```

---

## Règle principale

```
1 seul joueur global
```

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

## Lock joueur

```
UPDATE game
SET player = user.id
```

---

## Release

```
UPDATE game
SET player = null
```

---

## Problème critique

```
❌ pas atomique → race condition possible mais complexe à résoudre
```

---

## Accès

```
/game?token=XXX
```

---

## Lecture token

```
URLSearchParams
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

## Cas

| Cas          | Résultat |
| ------------ | -------- |
| pas de game  | redirect |
| player autre | refus    |
| player null  | lock     |
| player = moi | OK       |

---

## Score

```
SELECT users.score
```

---

## Realtime

```
on change game → refetch
```

---

## Quitter

```
UPDATE game SET player = null
→ redirect leaderboard
```

---

## Channel

```
"scores-live"
```

---

## Event

```
postgres_changes on game
```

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