## Hook unique

```
useAuth()
```

A utiliser dans chaque page qui demande d'être connecté, la fonction vérifie la connexion, redirige vers le login si nécéssaire et renvoie l'objet utilisateur pour la page.

---

## Flow

```
getUser()
   ↓
user ?
 ├── non → /login
 └── oui
       ↓
route = /panel ?
       ↓
admin check
```

---

## Admin

```ts
user.id === NEXT_PUBLIC_ADMIN
```

---

## Protection réelle

| Route          | Protection    |
| -------------- | ------------- |
| pages normales | login         |
| /panel         | login + admin |

---

## Limites (à cause de l'utilisation de github pages)

```diff
❌ check côté client uniquement
❌ bypass possible via requêtes directes
```