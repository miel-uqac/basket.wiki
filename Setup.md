```bash
git clone <url>
cd <dossier>
npm i
npm run dev
```

Build :

```bash
npm run build
```

Output : `out/`

---

## Stack

| Tech      | Rôle          | Doc                                                          |
| --------- | ------------- | ------------------------------------------------------------ |
| Next.js   | App / routing | [https://nextjs.org/docs](https://nextjs.org/docs)           |
| React     | UI            | [https://react.dev](https://react.dev)                       |
| Tailwind  | Styling       | [https://tailwindcss.com/docs](https://tailwindcss.com/docs) |
| shadcn/ui | Components    | [https://ui.shadcn.com](https://ui.shadcn.com)               |
| Supabase  | Backend       | [https://supabase.com/docs](https://supabase.com/docs)       |

---

## Structure

```
app/           → pages
components/    → UI
hooks/         → logique (auth)
lib/           → accès Supabase
public/        → assets
```