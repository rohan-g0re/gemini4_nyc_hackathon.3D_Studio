# Studio

<p align="center">
  <img src="docs/img/studio.jpg" alt="Studio: say it, see it in your room, check out for real" width="720">
</p>

Say it, see it in your room, check out for real.

Studio is a voice-controlled interior design studio in the browser. You stand in a
3D room and talk; Gemini turns what you say into edits to the scene, furnishing it
from a catalog of ready 3D models and generating wall art from your words.
When the room looks right, the things in it become a real Shopify cart you can pay
for on each merchant's own checkout page.

Live demo: <https://hackathon.sparkyidea.com>

## Architecture

<p align="center">
  <img src="docs/img/architecture.png" alt="Studio architecture" width="820">
</p>

A fast editor model turns each spoken sentence into scene edits; broad briefs go to a designer model. The server checks the edits, and the client applies them in order using catalog models and generated wall art.

## What it does

- **Talk to the room.** Live speech-to-text feeds a fast editor that moves, adds,
  swaps and restyles objects ("put a lamp on that table", "make the walls darker").
- **Design a whole room.** Broad briefs ("a warm library", "more modern") go to a
  designer agent that plans one coherent look and applies it as scene edits.
- **Real furniture, real models.** Items come from a catalog of 682 products, each
  with a procedural three.js model written by Gemini; wall images and art are
  generated from the prompts the agents write.
- **Shop the look and check out.** Each object maps to one buyable Shop listing; one
  button creates a Shopify checkout per merchant (see
  [docs/shopify-checkout.md](docs/shopify-checkout.md)).

## How it works

```
apps/
  web/       front end: Vite, React, three.js, TanStack Router (port 5273)
  server/    back end: Hono on Node, Gemini agents and shop routes (port 8787)
  edge/      Cloudflare Worker: serves the web build, forwards /api to the server
packages/
  catalog/   pre-built shop catalog: listings, images, build(THREE) models
  placement/ mounting and support-surface rules for placing objects
  ui/        shared shadcn/ui components
  config/    shared tsconfig base
scripts/     dev utilities
```

The browser streams speech to the server, which runs Gemini with scene-editing
tools. Prompts live in `apps/server/prompts/`: `orchestrator.txt` (the fast live
editor), `designer.txt` (whole-room design briefs) and `codegen.txt` (writes
the `build(THREE)` model functions behind the catalog). `apps/web/src/types.ts` is the contract between
the server and the front end.

## Getting started

Needs [Bun](https://bun.sh). Put `GEMINI_API_KEY=...` in the repo-root `.env`, then:

```bash
bun install
bun run dev          # both apps: web on :5273, server on :8787
bun run dev:web      # front end only
bun run dev:server   # back end only
bun run check-types
```

The web dev server proxies `/api` to the server (set `API_URL` to point it
elsewhere). `bun run deploy` deploys the Cloudflare Worker in `apps/edge`.

### Shared UI

Add shadcn/ui components to the shared package from the repo root:

```bash
npx shadcn@latest add dialog popover -c packages/ui
```

Import them as `@gemini-hack/ui/components/<name>`.

## Credits

Built at the Gemini 4 NYC hackathon in November 2026. This is a fork of
[jingerpie/gemini-hack](https://github.com/jingerpie/gemini-hack), the team
repository, built with Jing Chen.
