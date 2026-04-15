## État actuel

```
❌ aucune sécurité serveur
❌ tout côté client
```

---

## Actions sensibles exposées

```
UPDATE users.score
UPDATE game.player
DELETE game
INSERT game
```

---

## Admin

```
check uniquement via env
```

---

## Risques

```
- takeover game
- score cheat
- spam reset
```

---

# TODO

## Critique

```
- RLS sur game
- RLS sur users
- lock player sécurisé
- score via function
```

---

## Important

```
- remplacer DELETE/INSERT par UPDATE
- protéger panel côté DB
```

---

## Optionnel

```
- logs
- historique game
```