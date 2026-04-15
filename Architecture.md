## Vue globale

```
[ Client Next.js ]
        ↓
[ Supabase ]
   ├── Auth
   ├── Database
   └── Realtime
```

👉 aucune API backend custom

---

## Variables importantes

```env
NEXT_PUBLIC_PROJECT_URL
NEXT_PUBLIC_ADMIN
NEXT_PUBLIC_GAME_REFRESH
NEXT_PUBLIC_IDLE_REFRESH
```

---

## Temps système

| Variable     | Rôle           |
| ------------ | -------------- |
| GAME_REFRESH | rotation token |
| IDLE_REFRESH | timeout joueur |