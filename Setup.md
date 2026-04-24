## Prérequis

- [Node.js](https://nodejs.org/) (version 18 ou supérieure)
- [npm](https://www.npmjs.com/) (inclus avec Node.js)
- [Git](https://git-scm.com/)

## Installation

Cloner le dépôt, puis installer les dépendances :

```bash
git clone https://github.com/miel-uqac/basket.git
cd basket
git checkout web
npm install
```

## Lancer le serveur de développement

```bash
npm run dev
```

Le site est ensuite accessible à l'adresse affichée dans le terminal (généralement `http://localhost:3000`). Les modifications apportées au code sont automatiquement reflétées dans le navigateur sans avoir à relancer le serveur.

## Compiler le site pour la production

```bash
npm run build
```

Le résultat de la compilation est généré dans le dossier `out/`, qui contient le site statique prêt à être déployé.

## Stack technique

| Technologie | Rôle | Documentation |
| --- | --- | --- |
| Next.js | Framework React pour la génération du site statique | https://nextjs.org/docs |
| React | Bibliothèque d'interface utilisateur, base de Next.js | https://react.dev |
| Tailwind CSS | Framework CSS utilitaire pour le style | https://tailwindcss.com/docs |
| shadcn/ui | Composants d'interface pré-construits | https://ui.shadcn.com |
| Supabase | Backend (base de données, authentification, temps réel) | https://supabase.com/docs |
| Lucide React | Bibliothèque d'icônes SVG | https://lucide.dev/guide |

## Structure du projet

```
basket/
├── app/                        # Pages du site (routing Next.js App Router)
│   ├── layout.tsx              # Layout global : barre du haut, barre du bas, wrapping de toutes les pages
│   ├── page.tsx                # Page racine "/" : redirige automatiquement vers /leaderboard
│   ├── login/page.tsx          # Page de connexion (email + mot de passe)
│   ├── signup/page.tsx         # Page de création de compte
│   ├── leaderboard/page.tsx    # Page principale après connexion : classement + navigation
│   ├── account/page.tsx        # Page du compte : infos, stats, déconnexion, suppression
│   ├── qr/page.tsx             # Lecteur de QR code via la caméra
│   ├── game/page.tsx           # Page de jeu : accessible via le token du QR code
│   └── panel/page.tsx          # Panneau administrateur (réservé au compte admin)
│
├── components/                 # Composants React réutilisables
│   ├── uqac-utils.tsx          # Composants de base : Button, UqacBox, Wrapper, LoadingBox, InputBox
│   ├── page-elements.tsx       # Éléments de mise en page globale : TopBar, BottomBar, UqacLogo
│   ├── leaderboard.tsx         # Tableau du classement avec mise à jour en temps réel
│   ├── user-stats.tsx          # Statistiques d'un utilisateur (buts marqués, etc.)
│   ├── qrcode-img.tsx          # Génération et affichage d'un QR code sous forme d'image
│   └── ui/                     # Composants shadcn/ui (table, button, etc.)
│
├── hooks/
│   └── useAuth.ts              # Hook d'authentification : vérifie la session, redirige si non connecté
│
├── lib/
│   ├── uqac-lib.ts             # Fonctions utilitaires : getClient(), getUser(), checkQrData(), formatDate()
│   └── utils.ts                # Utilitaire Tailwind (fusion de classes CSS)
│
├── public/
│   └── fonts/                  # Police Montserrat (variable)
│
├── .env                        # Variables d'environnement (voir page Architecture)
├── next.config.mjs             # Configuration Next.js (export statique activé)
├── tailwind.config.ts          # Configuration Tailwind (couleurs personnalisées, etc.)
└── tsconfig.json               # Configuration TypeScript
```

La structure `app/` suit les conventions du [App Router de Next.js](https://nextjs.org/docs/app). Chaque sous-dossier contenant un fichier `page.tsx` correspond à une route accessible dans le navigateur.
