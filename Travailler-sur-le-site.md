## Installation / Dev

```bash
git clone <url>
cd <dossier>
npm i
npm run dev
```

---

## Build (site statique)
```bash
npm run build
```

Output statique : `out/`

---

## Stack utilisée
* shadcn/ui (composants de base)
* lucide-react (icônes)
* Tailwind CSS

Je conseille de lire la doc de React / Next.js / Tailwind / shadcn pour comprendre correctement :)

---

## Structure du projet

```
root
├── .env → variables d'env + config
├── .gitignore
├── components.json → shadcn
├── next-env.d.ts
├── next.config.js → config dev/prod (URL différente local/prod)
├── next.config.mjs
├── package.json
├── package-lock.json
├── postcss.config.mjs
├── tailwind.config.ts → config Tailwind + couleurs UQAC
├── tsconfig.json
└── README.md
```

### App (Next.js)

```
app
├── favicon.ico → icône site
├── globals.css → CSS global
├── layout.tsx → layout principal
├── page.tsx → page vide base
│
├── account/page.tsx → compte utilisateur
├── game/page.tsx → partie (/game?token=...)
├── leaderboard/page.tsx → leaderboard
├── login/page.tsx → login
├── panel/page.tsx → panel admin
├── qr/page.tsx → scan QR
└── signup/page.tsx → inscription
```

## Components

```
components
├── leaderboard.tsx → composant leaderboard réutilisable
├── page-elements.tsx → topbar / bottombar / logo UQAC
├── qrcode-img.tsx → texte → QR React node
├── uqac-utils.tsx → composants UI réutilisables
├── user-stats.tsx → stats utilisateur
│
└── ui (shadcn)
    ├── button.tsx
    └── table.tsx
```

## Hooks

```
hooks
└── useAuth.ts
```

- Vérifie login user
- Redirige si non connecté
- Retourne user
- Vérifie accès admin (panel)

## Lib

```
lib
├── uqac-lib.ts → fonctions (supabase client, user, QR check, etc.)
└── utils.ts → Tailwind utils (ne pas toucher)
```

## Public

```
public/fonts
└── Montserrat-VariableFont_wght.ttf
```

## Notes importantes

* Couleurs UQAC ajoutées dans Tailwind (`text-uqac-green`, `bg-uqac-green`, etc.)
* `isLoading` utilisé partout pour feedback UI (redirections router)

## Panel admin

* Route : `/panel`
* Réservé à : `truqac@gmail.com`
* Mot de passe = email
* Utilisé sur Raspberry Pi

---

## Supabase

### Tables

* users
  * user_id → id auth supabase
  * username → partie gauche email
  * score → int (défaut 0)
* game
  * pk → toujours 1
  * id → token actuel
  * last_id → ancien token (rolling IDs)
  * player → joueur actuel / null

### Rolling IDs
* Permet de gérer les scans QR pendant changement de token
* Si match last_id → fallback sur id
* Relance du check automatiquement

---

# Backend (Supabase / Edge Functions)

## Principe actuel
Pas de backend classique → tout passe par :
- client Next.js
- Supabase
- Edge Functions

donc sécurité à renforcer avec RLS.

---

## Création de compte

Flow :
- création user côté Supabase Auth
- hook/interception avant validation
- check email (blocage domaines)
- Edge Function `uqac-lock`
- insertion dans `users`

`uqac-lock` :
- valide l’email
- applique règles d’accès
- peut bloquer la création
- sert aussi à compléter la création DB

---

## Suppression user

Edge Function `delete-user` :
- reçoit JWT
- vérifie identité
- supprime le user dans Supabase

utilisé car pas d’API admin côté front

---

## Problème actuel

- pas de vrai backend sécurisé
- logique critique côté client
- sécurité dépend de Supabase uniquement

---

## À faire

- activer RLS partout
- sécuriser tables `users` / `game`
- déplacer logique sensible dans Edge Functions
- verrouiller écritures client