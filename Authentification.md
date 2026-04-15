## Hook unique

```
useAuth()
```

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

## Limite

```diff
❌ check côté client uniquement
❌ bypass possible via requêtes directes
```