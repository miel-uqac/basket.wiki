## Principe général

L'authentification est entièrement gérée via [Supabase Auth](https://supabase.com/docs/guides/auth). Pour toute page qui nécessite d'être connecté, le hook `useAuth()` doit être appelé au début du composant.

## Le hook `useAuth`

Le hook est défini dans `hooks/useAuth.ts`. Son fonctionnement est le suivant :

1. Il interroge Supabase pour vérifier si une session est active (`getUser()`).
2. Si aucun utilisateur n'est connecté, il redirige automatiquement vers `/login`.
3. Si la route actuelle est `/panel`, il vérifie en plus que l'identifiant de l'utilisateur correspond à la variable d'environnement `NEXT_PUBLIC_ADMIN`. Si ce n'est pas le cas, il redirige également vers `/login`.
4. Il retourne l'objet `user` de Supabase, qui contient notamment `user.id`, `user.email`, `user.created_at` et `user.last_sign_in_at`.

```ts
// Utilisation dans une page protégée
const user = useAuth()
```

Le hook retourne `null` pendant la vérification. Les pages doivent donc conditionner leur affichage à la présence de `user` pour éviter tout rendu prématuré.

```tsx
// Exemple typique dans une page
const user = useAuth()

return (
    <Wrapper>
        {user ? (
            <p>Bonjour {user.email}</p>
        ) : (
            <LoadingBox />
        )}
    </Wrapper>
)
```

## Flux de vérification

```
Appel de useAuth()
        │
        ▼
  getUser(client)
        │
  ┌─────┴─────┐
  │           │
null        user
  │           │
  ▼           ▼
/login   route = /panel ?
              │
        ┌─────┴──────┐
        │            │
       non          oui
        │            │
        ▼            ▼
    setUser()   user.id === NEXT_PUBLIC_ADMIN ?
                     │
               ┌─────┴──────┐
               │            │
              oui           non
               │            │
               ▼            ▼
           setUser()      /login
```

## Protection des routes

| Route | Protection |
| --- | --- |
| `/login`, `/signup` | Aucune (pages publiques) |
| `/leaderboard`, `/account`, `/qr`, `/game` | Connexion requise |
| `/panel` | Connexion requise + compte admin |

## Limites de sécurité

La vérification du compte admin s'effectue uniquement côté client, en comparant `user.id` à la valeur de `NEXT_PUBLIC_ADMIN` définie dans le fichier `.env`. Cette variable étant publique (exposée dans le bundle JavaScript), elle est visible par n'importe qui qui inspecte le code source du site.

Par conséquent, la protection de `/panel` est purement visuelle : elle empêche l'accès via l'interface, mais ne protège pas les données contre des requêtes directes à l'API Supabase. Cette limitation est une conséquence directe de l'absence de serveur, imposée par l'hébergement sur GitHub Pages. Pour une vraie sécurisation, il faudrait mettre en place des [Row Level Security (RLS)](https://supabase.com/docs/guides/database/postgres/row-level-security) côté Supabase (voir la page [Misc](Misc)).
