```bash
git clone https://github.com/miel-uqac/basket.git
cd basket
git checkout web (si applicable)
npm i
```

Travailler sur le site en local :

```
npm run dev
```

Le site sera accessible en local via un url donnée dans le terminal.

Build le site en statique pour déploiement :

```bash
npm run build
```

Output : `out/`

## Stack

| Tech      | Rôle                 | Documentation                                                |
| --------- | -------------------- | ------------------------------------------------------------ |
| Next.js   | Framework            | [https://nextjs.org/docs](https://nextjs.org/docs)           |
| React     | Base de nextjs       | [https://react.dev](https://react.dev)                       |
| Tailwind  | CSS                  | [https://tailwindcss.com/docs](https://tailwindcss.com/docs) |
| shadcn/ui | Components pré-faits | [https://ui.shadcn.com](https://ui.shadcn.com)               |
| Supabase  | Backend              | [https://supabase.com/docs](https://supabase.com/docs)       |
| Lucide    | Icônes               | [https://lucide.dev/guide/](https://lucide.dev/guide/)       |

## Structure

```
app/           → pages
components/    → éléments réutilisablees
hooks/         → système d'authentification
lib/           → fonctions
public/        → assets
```

La documentation de nextjs explique plus en détail le rôle de chacun des dossiers.