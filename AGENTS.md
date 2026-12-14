<!-- BEGIN:nextjs-agent-rules -->
# This is NOT the Next.js you know

This version (`next@16.2.9`) has breaking changes — APIs, conventions, and file structure may all differ from your training data. After installing dependencies, read the relevant guide in `node_modules/next/dist/docs/` before writing any code. Heed deprecation notices.
<!-- END:nextjs-agent-rules -->

# AGENTS.md — AI Deal Finder

Single source of truth for agent guidance in this repository. Keep `CLAUDE.md` as a thin pointer (`@AGENTS.md`) and update this file whenever project structure, commands, or deployment configuration change.

## Overview

`ai-deal-finder` is a Danish-language AI PC hardware shopping assistant built with Next.js App Router, React, and TypeScript, deployed to Cloudflare Workers via OpenNext.

- **Framework & UI:** Next.js `16.2.9` (App Router under `src/app/`), React `19.2.4`, TypeScript `^5` (`@/*` mapped to `./src/*` in `tsconfig.json`), Tailwind CSS `^4` (`postcss.config.mjs`), ESLint `^9` (`eslint.config.mjs`).
- **AI SDKs:** `@google/generative-ai` (`^0.24.1`, model `gemini-2.5-flash`) and `@anthropic-ai/sdk` (`^0.104.1`, model `claude-haiku-4-5`).
- **Deployment target:** Cloudflare Workers via `@opennextjs/cloudflare` (`^1.19.11`) and `wrangler` (`^4.100.0`).

## Repository Layout

- `src/app/page.tsx`, `src/app/page.css`, `src/app/globals.css`, `src/app/layout.tsx` — Client UI flow (`input` → `clarify` → `results`) and standalone HTML export.
- `src/app/api/clarify/route.ts` — `POST /api/clarify` generates 2 multiple-choice follow-up questions (or mock questions if API keys are missing/dummy).
- `src/app/api/evaluate/route.ts` — `POST /api/evaluate` ranks a Top 5 hardware recommendation list (or mock products if API keys are missing/dummy); store search results are currently mocked (`mockSearchResults`).
- `next.config.ts` — Calls `initOpenNextCloudflareForDev()` from `@opennextjs/cloudflare` for local dev bindings.
- `open-next.config.ts` — Minimal `defineCloudflareConfig({})` (no R2 or Durable Objects configured).
- `wrangler.jsonc` — Active Wrangler configuration for Cloudflare Workers.
- `wrangler.toml.bak` — Legacy Cloudflare Pages backup (`pages_build_output_dir = ".open-next/assets"`, `compatibility_date = "2024-09-23"`); inactive.
- `public/_headers` — Static asset caching headers (`/_next/static/*` immutable cache).
- `.github/workflows/deploy.yml` — Automated Cloudflare Workers deployment on push to `main` (runs on `ubuntu-latest`, Node 22).
- `list-models.js`, `test-claude.js`, `test-gemini.js` — Standalone root ad-hoc scripts for testing AI provider keys/models (`test-gemini.js` still references `gemini-1.5-flash`, whereas API routes use `gemini-2.5-flash`).
- `docs/AGENT_LOG.md` — Shared session log; append a concise entry before finishing or handing off work.

## Commands

`.npmrc` sets `legacy-peer-deps=true`. In CI, dependencies are installed with `npm ci --legacy-peer-deps`.

All scripts defined in `package.json`:

| Command | Underlying Script | Purpose |
| --- | --- | --- |
| `npm run dev` | `next dev` | Start local Next.js dev server |
| `npm run build` | `next build` | Standard Next.js production build |
| `npm run start` | `next start` | Start Next.js production server |
| `npm run lint` | `eslint` | Run ESLint (`eslint-config-next` core-web-vitals + typescript) |
| `npm run build:cf` | `opennextjs-cloudflare build` | Build worker & assets into `.open-next/` |
| `npm run build:pages` | `opennextjs-cloudflare build && node -e "require('fs').copyFileSync('.open-next/worker.js', '.open-next/assets/_worker.js')"` | Legacy Pages-compatible copy of worker into `.open-next/assets/_worker.js` |
| `npm run preview` | `opennextjs-cloudflare build && opennextjs-cloudflare preview` | Build and preview locally on Cloudflare Workers runtime |
| `npm run upload` | `opennextjs-cloudflare build && opennextjs-cloudflare upload` | Build and upload worker version |
| `npm run deploy` | `opennextjs-cloudflare build && opennextjs-cloudflare deploy` | Build and deploy to Cloudflare Workers |
| `npm run cf-typegen` | `wrangler types --env-interface CloudflareEnv cloudflare-env.d.ts` | Generate `CloudflareEnv` types from `wrangler.jsonc` |

## Cloudflare Configuration & Bindings

Active configuration in `wrangler.jsonc`:
- **Name:** `ai-deal-finder`
- **Entrypoint:** `.open-next/worker.js`
- **Compatibility:** `compatibility_date: "2026-06-12"`, `compatibility_flags: ["nodejs_compat"]`
- **Bindings:** `assets` bound to `ASSETS` serving `.open-next/assets` (no KV, R2, D1, or Durable Objects bindings are configured).
- **Module rules:** ESModule (`**/*.mjs`), CommonJS (`**/*.cjs`), Data (`**/*.wasm`, `**/*.sql`).
- **CI Deploy:** `.github/workflows/deploy.yml` runs `npm run build:cf` followed by `npx opennextjs-cloudflare upload && npx wrangler versions deploy --yes --config wrangler.jsonc`.

## Environment Variables & Mock Behavior

- `GOOGLE_GEMINI_API_KEY` — Used by `src/app/api/clarify/route.ts` and `src/app/api/evaluate/route.ts` with `gemini-2.5-flash`.
- `ANTHROPIC_API_KEY` — Used by `src/app/api/clarify/route.ts` and `src/app/api/evaluate/route.ts` with `claude-haiku-4-5`.
- When the selected provider's key is unset or equals `dummy_gemini_key` / `dummy_anthropic_key`, both `/api/clarify` and `/api/evaluate` return deterministic mock responses instead of calling external APIs.
- Keep secrets out of git (`.env*` and `.dev.vars*` are gitignored; CI passes keys via GitHub Actions secrets).
