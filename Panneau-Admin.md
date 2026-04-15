## Nature

```
écran de contrôle (frontend uniquement)
```

---

## Accès

```
/panel
→ protégé par useAuth
```

---

## Rôles

```
- générer token
- afficher QR
- suivre joueur
- gérer score
- kick joueur
```

---

## Boucle principale

### Refresh token

```
every 1s:
  countdown--

if countdown <= 0:
  updateToken()
```

---

### Condition

```
si player actif:
  reset countdown
```

---

## Inactivité joueur

```
every 1s:
  inactivity--

if inactivity <= 0:
  kickPlayer()
```

---

## updateToken()

```
DELETE game WHERE pk=1
INSERT new row
```

avec :

```
id = new UUID
last_id = old token
player = null
```

---

## Kick joueur

```
updateToken()
updateToken()  # hack realtime
```

---

## Score

```
SELECT score
→ +10
→ UPDATE users
```

---

## QR

```
PROJECT_URL + /game?token=XXX
```

---

## Temps réel

```
subscribe game table
→ update UI
```
