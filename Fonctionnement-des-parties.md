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
❌ pas atomique → race condition possible
```

---
