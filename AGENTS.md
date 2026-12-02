# worldku-mcp

Public repository (MIT) for the Worldku memory MCP server: one Cloudflare Worker at `https://mcp.worldku.com/mcp`. Anything committed here is public, so keep internal context, account names and plans out of code, comments and commit messages.

## What it depends on

- The Worker has no database of its own. It calls the central Supabase project over PostgREST with a service-role key (`src/db.ts`) and the AI gateway for query embeddings (`src/embed.ts`).
- The database functions, tables, columns, error codes and credential formats it relies on are listed in one place: the platform monorepo's `docs/app-platform/contracts/mcp.md`. Read it before changing a call here, and update it in the same change when this Worker starts or stops using something. Nothing in the platform's own build or tests exercises this Worker.
- Schema migrations are written in the platform monorepo, never here. `RESOURCE_URI`, `AUTH_SERVER_URL` and the token prefixes must stay byte-identical with the Hub (contract §3.2).

## Commands

```bash
pnpm install --frozen-lockfile
pnpm lint && pnpm type-check && pnpm test   # what CI runs
pnpm run deploy                             # wrangler deploy; `pnpm deploy` is a different, built-in command
```

A push to `main` runs CI only; it does not deploy. Deploy from a clean `main` after the checks pass, then confirm the live version with `pnpm exec wrangler deployments list`.

## Conventions

- Zero runtime dependencies; keep it that way unless the platform owner agrees.
- Tools fire only on the user's explicit ask. Tool descriptions are user-visible text: changing their wording needs the owner's approval.
- Never log keys, tokens, queries or conversation text.
- When a tool, its cost or the connect flow changes, update `README.md`, `server.json` and the Hub's MCP docs page together.
