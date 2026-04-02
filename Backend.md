Initialement, le backend devait être réalisé avec **Firebase**, une plateforme proposée par Google permettant de gérer l’authentification, les bases de données et l’hébergement côté serveur.

Cependant, plusieurs problèmes sont apparus :
- Une évolution des **tarifs**, rendant la solution moins intéressante.
- Une utilisation jugée **complexe** pour certains besoins spécifiques.

Le projet a donc été migré vers **Supabase**.

## Pourquoi Supabase

**Supabase** est une alternative open-source à Firebase qui repose sur une base de données **SQL (PostgreSQL)**, contrairement à Firebase qui utilise principalement du NoSQL.

Les avantages principaux dans ce projet :

- **Base de données SQL** : plus structurée et adaptée aux relations complexes.
- **Authentification intégrée** : gestion simple des utilisateurs (inscription, connexion, sessions).
- **Fonctionnalités backend complètes** : API auto-générée, gestion des rôles, sécurité.

## Gestion de l'authentification

Une des contraintes du projet était de limiter la création de comptes aux adresses email UQAC uniquement. Pour cela, la documentation officielle a été utilisée sur ce cas précis, cette dernière [disponible ici](https://supabase.com/docs/guides/auth/auth-hooks/before-user-created-hook?queryGroups=language&language=http). Elle explique qu’il est possible de mettre en place un *hook* qui s’exécute lors d’un événement spécifique. Ici, il est configuré sur l’événement `BEFORE_USER_CREATED` afin de contrôler chaque tentative de création de compte.

Le fonctionnement est le suivant : lorsqu’un utilisateur tente de créer un compte, le hook se déclenche et envoie les informations à une *edge function* (une API). Cette fonction exécute une vérification pour déterminer si la création est autorisée. Elle renvoie ensuite une réponse au hook, qui accepte ou refuse la création du compte en fonction du résultat.

Cependant, la mise en place a pris plus de temps que prévu. Malgré une documentation claire, le hook ne fonctionnait pas et renvoyait l’erreur : `AuthApiError: Invalid payload sent to hook`. Il s’agit en réalité d’un [bug connu de Supabase](https://github.com/supabase/auth/issues/2235), documenté sur GitHub et toujours présent durant le développement du projet.

Un correctif a bien été proposé, mais il a été publié après la création du projet Supabase utilisé, ce qui signifie qu’il n’en bénéficie pas. Il a donc fallu utiliser une solution de contournement : renvoyer un code HTTP `422 Unprocessable Entity`, puis gérer ce cas côté site en affichant un message personnalisé comme « impossible de créer un compte avec cet email ». En effet, à cause du bug, il est impossible de définir directement un message d’erreur via le hook. En effet, en théorie la réponse aurait du être :

```json
{
  "error": {
    "http_code": 400,
    "message": "Only company emails are allowed to sign up."
  }
}
```

Mais à cause du bug, la seule réponse valable lors d'un refus est :

```json
HTTP/1.1 422 Unprocessable Entity
```

Le code de la edge function est donc le suivant :

```js
import { Webhook } from 'https://esm.sh/standardwebhooks@1.0.0'

const allowedDomains = ['uqac.ca', 'etu.uqac.ca']

Deno.serve(async (req) => {
  const payload = await req.text()
  const secret = Deno.env.get('BEFORE_USER_CREATED_HOOK_SECRET')?.replace('v1,whsec_', '')
  const headers = Object.fromEntries(req.headers)

  const wh = new Webhook(secret)

  try {
    const { user } = wh.verify(payload, headers)
    const domain = (user.email ?? '').split('@')[1]

    if (!allowedDomains.includes(domain)) {
      return new Response('{}', { status: 422, headers: { 'Content-Type': 'application/json' } })
    }

    return new Response('{}', { status: 200, headers: { 'Content-Type': 'application/json' } })
  } catch (err) {
    return new Response('{}', { status: 422, headers: { 'Content-Type': 'application/json' } })
  }
})
```

## Configuration des tables

Afin de pouvoir faire des reqûetes à l'API Supabase, il faut exposer les tables, pour cela le script suivant à été lancé :

```sql
GRANT USAGE ON SCHEMA basket TO anon, authenticated, service_role;
GRANT ALL ON ALL TABLES IN SCHEMA basket TO anon, authenticated, service_role;
GRANT ALL ON ALL ROUTINES IN SCHEMA basket TO anon, authenticated, service_role;
GRANT ALL ON ALL SEQUENCES IN SCHEMA basket TO anon, authenticated, service_role;
ALTER DEFAULT PRIVILEGES FOR ROLE postgres IN SCHEMA basket GRANT ALL ON TABLES TO anon, authenticated, service_role;
ALTER DEFAULT PRIVILEGES FOR ROLE postgres IN SCHEMA basket GRANT ALL ON ROUTINES TO anon, authenticated, service_role;
ALTER DEFAULT PRIVILEGES FOR ROLE postgres IN SCHEMA basket GRANT ALL ON SEQUENCES TO anon, authenticated, service_role;
```

Ce dernier doit être relancé à chaque nouvelle table de crée.

## Résumé

- Migration de **Firebase** vers **Supabase** pour des raisons de coût et de simplicité.
- Utilisation de **PostgreSQL** pour une base de données relationnelle.
- Mise en place d’un système d’authentification avec restriction par domaine email.
- Utilisation d’**Edge Functions** pour ajouter une logique personnalisée côté serveur lors du login.