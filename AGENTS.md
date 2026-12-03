# AGENTS.md — Glbify

Entry point for AI coding agents. The full repo rules live in [GEMINI.md](GEMINI.md); this file
only states the non-negotiables and where to look.

## Read First

| Need | File |
| --- | --- |
| Module map, data pipeline, boundaries | [ARCHITECTURE.md](ARCHITECTURE.md) |
| Repo layout, conventions, commands | [GEMINI.md](GEMINI.md) |
| Format/three.js pitfalls, coordinate systems | [docs/KNOWLEDGE.md](docs/KNOWLEDGE.md) |
| UI tokens and component rules | [DESIGN.md](DESIGN.md) |
| Current queue | [TASKS.md](TASKS.md) |

## Non-Negotiables

- **100% client-side.** No upload, no telemetry, no server-side conversion. Offline PWA must keep working.
- **No framework.** Vite + vanilla ES modules + Tailwind 4. Do not add React/Vue/Svelte.
- **Respect module boundaries.** `src/ui` never imports three.js; `src/io` owns format work;
  `src/core` owns the runtime; `src/main.js` only orchestrates.
- **Files stay small.** Target < 200 lines. Split by responsibility before a file grows.
- **Dispose GPU resources.** Geometries, materials, textures, and render targets must be released
  on model swap (`src/utils/dispose.js`). A leak is a bug, not a follow-up.
- **Worker work stays in the worker.** STL/PLY/OBJ parsing and texture decode belong off the main thread.
- **No empty catch blocks.** Log with context or surface a toast; silent failure is forbidden.
- **i18n is mandatory.** Every user-facing string goes through `t()` in `src/i18n/index.js` (TR + EN).
- **Verify before claiming done.** `npm test`, `npm run test:cli`, `npm run build`, plus a browser check.

## Commands

```bash
npm run dev        # sync decoders + Vite dev server
npm run build      # production build (PWA)
npm test           # vitest unit suite
npm run test:cli   # CLI package tests
npm run test:e2e   # Puppeteer end-to-end
npm run glbify     # CLI entry point
```

## Change Discipline

1. Read the current file before editing; never rewrite a module to change one block.
2. Keep diffs additive and scoped. Do not reformat untouched code.
3. Add a CHANGELOG.md line for user-visible changes.
4. Never commit `public/draco/` (generated) or large media.

## Hafıza
- Oturum başında .agents/memory/MEMORY.md indeksini oku.
