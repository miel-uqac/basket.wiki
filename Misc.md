## État actuel

```
❌ aucune sécurité serveur
❌ tout côté client (limitation imposée par le prof mais un grand problème de sécurité et facilité de développement)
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

Vérifie uniquement via le fichier .env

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

L'utilisation du RLS va permettre de résoudre la majorité des problèmes de sécurité si correctement configuré. L'utilisation des JWT via supabase également.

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