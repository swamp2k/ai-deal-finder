# Agent Log

## 2026-11-30 — Unify Agent Docs (`chore/unify-agent-docs`)
- **Agent used:** Antigravity (Gemini 4 Hydrogen)
- **Summary of changes:**
  - Fact-checked `AGENTS.md` and `CLAUDE.md` against `package.json`, `wrangler.jsonc`, `wrangler.toml.bak`, `open-next.config.ts`, `next.config.ts`, `.github/workflows/deploy.yml`, `.npmrc`, `tsconfig.json`, `eslint.config.mjs`, and `src/app/`.
  - Expanded `AGENTS.md` into the single source of truth covering the Next.js `16.2.9` warning, repository layout, verified npm scripts, Cloudflare Workers (`wrangler.jsonc`) `ASSETS` binding and CI deploy pipeline, and API key / mock fallback behavior.
  - Replaced `CLAUDE.md` with `@AGENTS.md` plus the strict pointer notice.
  - Created `docs/AGENT_LOG.md` with this initial state entry.
- **Gotchas / Decisions:**
  - `node_modules/` is not installed in a fresh worktree (`node_modules/next/dist/docs/` only exists after `npm install`; `.npmrc` sets `legacy-peer-deps=true`).
  - `wrangler.toml.bak` is an inactive legacy Cloudflare Pages config (`pages_build_output_dir`); active Workers config is `wrangler.jsonc` with `ASSETS` binding and minimal `open-next.config.ts` (no R2 or Durable Objects).
  - `src/app/api/clarify/route.ts` and `src/app/api/evaluate/route.ts` use `gemini-2.5-flash` and `claude-haiku-4-5`, whereas root `test-gemini.js` still references `gemini-1.5-flash`.
  - Product store search in `src/app/api/evaluate/route.ts` currently uses hardcoded `mockSearchResults`.
- **Next steps:**
  - Review and merge `chore/unify-agent-docs` into `main` when ready.
