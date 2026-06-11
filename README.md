# Empty Only Env Template

This template is intentionally minimal.

Use it when you want D1V to create:

- a GitHub repository
- a workspace
- project-scoped environment variables
- optional integrations such as PAI, Pay, Storage, Resend, and Database

without also bootstrapping a full product codebase.

## What You Get

After creating a project from this template, D1V can provision and sync these values for you:

- `D1V_PAI_BASE_URL`
- `D1V_PAI_API_KEY`
- `PAY_BASE_URL`
- `PAY_API_TOKEN`
- `STORAGE_BASE_URL`
- `STORAGE_API_KEY`
- `STORAGE_PROJECT_ID`
- `STORAGE_PROJECT_EMAIL`
- `STORAGE_PUBLIC_BASE_URL`
- `RESEND_API_KEY`
- `DATABASE_URL`
- `PGHOST`
- `PGPORT`
- `PGDATABASE`
- `PGUSER`
- `PGPASSWORD`
- `NEON_PROJECT_ID`
- `NEON_BRANCH_NAME`

The exact set depends on which integrations are enabled for the project.

## Start Here

1. Open the project in D1V.
2. Go to the environment variables tab.
3. Copy the values you need into your app, worker, script, or external repository.
4. Read the provider docs below before wiring production flows.

## Provider References

### D1V PAI

- Base URL: `https://pai.d1v.ai/v1`
- Usage style: OpenAI-compatible API
- Example route used in this repo: `GET /v1/models`

Quick example:

```bash
curl https://pai.d1v.ai/v1/models \
  -H "Authorization: Bearer $D1V_PAI_API_KEY"
```

```bash
curl https://pai.d1v.ai/v1/chat/completions \
  -H "Authorization: Bearer $D1V_PAI_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "gpt-4.1-mini",
    "messages": [
      {"role": "user", "content": "Say hello from D1V PAI"}
    ]
  }'
```

### D1V Pay

- Product site: `https://pay.d1v.ai`
- Template/runtime API base: `https://pay.d1v.ai/api`

Typical uses:

- create products
- create prices
- create checkout sessions
- receive webhook events

When using D1V templates, server-side code usually reads `PAY_BASE_URL` plus `PAY_API_TOKEN`.

### D1V Storage

- Service URL: `https://storage.d1v.ai`
- Common envs: `STORAGE_BASE_URL`, `STORAGE_API_KEY`, `STORAGE_PUBLIC_BASE_URL`

Typical uses:

- upload private files through a server
- store project-scoped assets
- generate public download URLs when appropriate

### Resend

- Official docs: `https://resend.com/docs`
- API reference: `https://resend.com/docs/api-reference/introduction`

Server-side example:

```ts
import { Resend } from "resend";

const resend = new Resend(process.env.RESEND_API_KEY);
```

### Neon / Postgres

- Neon docs: `https://neon.com/docs`
- Connection strings: `https://neon.com/docs/connect/connect-from-any-app`

Server-side example:

```bash
psql "$DATABASE_URL"
```

## Suggested Next Steps

- If you already have an existing app repo, copy these values into that repo and connect it to D1V.
- If you want a runnable starter instead, create a new project from one of the foundation or industry templates.
- If you only needed credentials first, keep this repository as a thin ops/documentation surface.
