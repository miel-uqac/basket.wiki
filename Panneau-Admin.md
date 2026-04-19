Le site possède un panneau admin qui sera affiché via le Raspberry Pi, son rôle sera de gérer les parties et afficher les QRCodes pour rejoindre.

## Accès

```
/panel
→ protégé par useAuth
```

## Rôles de la page

```
- générer token
- afficher QR
- suivre joueur
- gérer score
- kick joueur
```

## Boucle principale

### Refresh token

```
every 1s:
  countdown--

if countdown <= 0:
  updateToken()
```

### Condition

```
si player actif:
  reset countdown (on remet le refresh du token a la valeur max et on pause le countdown car partie en cours)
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
updateToken()  # update token est appelé deux fois, il y à une inconsistance avec le site et supabase realtime et un appel unique aléatoirement kick le joueur du panneau admin uniquement, kick le joueur de son appareil uniquement, ou les deux (fonctionnement attendu). le double appel à l'air de fonctionner mais peut produire 2 popups sur le client 
```

---

## Score

```
SELECT score
→ +10
→ UPDATE users
```

---

## Temps réel

```
subscribe game table
→ update UI
```
