## Vue globale

```
[ Client Next.js ]
        ↓
[ Supabase ]
   ├── Auth
   ├── Database
   └── Realtime
```

* aucune API backend custom

---

## Variables importantes

Le site est configurable via `.env` :

| Clé | Valeur | Docs |
| - | - | - |
| NEXT_PUBLIC_SUPABASE_URL | https://gphwidwmehfwigaowhyl.supabase.co | url du projet supabase |
| NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY | sb_publishable_iKN9Zt_CsBjS3_CiLzA94Q_1Rt-J5wT | clé publique du projet supabase pour l'API |
| NEXT_PUBLIC_PROJECT_VERSION | 2604100 | version du site (purement cosmétique) |
| NEXT_PUBLIC_ADMIN | 114efd28-23f1-4362-ba9b-97cc33d8b072 | id du compte qui peut aller sur le panneau admin |
| NEXT_PUBLIC_PROJECT_URL | https://miel-uqac.github.io/basket | url du site |
| NEXT_PUBLIC_GAME_REFRESH | 300 | temps avant que le qrcode d'une partie sans joueur soit regenéré (5mn) |
| NEXT_PUBLIC_IDLE_REFRESH | 180 | temps avant qu'un joueur soit exclu d'une partie sans rien faire (3mn) |

---

## Temps système

| Variable     | Rôle           |
| ------------ | -------------- |
| GAME_REFRESH | rotation token |
| IDLE_REFRESH | timeout joueur |