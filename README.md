# Whispering Cookbook

A playful recipe organizer where each recipe is a “card” with ingredients, steps, time, and tags, plus a built-in randomizer that generates a whimsical cooking prompt (e.g., “make something crunchy + citrus + 15 minutes”) to inspire what to cook. Users can add/edit recipes, drag-and-drop to reorder a weekly “menu board,” and filter/search by tags, time, or dietary notes; everything persists in localStorage. Includes a simple “pantry mode” where you tick ingredients you have and the app highlights recipes with the best match score, with clean shadcn/ui dialogs, tabs, and cards styled via Tailwind.

## Tech Constraints (WebContainer-Compatible)

This project runs live in spectators' browsers via StackBlitz WebContainers. Use only WebContainer-compatible dependencies:

- **Database**: PGlite (`@electric-sql/pglite`) — Postgres compiled to WASM
- **ORM**: Drizzle ORM (`drizzle-orm/pglite`)
- **No Turbopack**: Next.js MUST use `next dev --no-turbopack` (set in package.json scripts). Turbopack requires native bindings unavailable in WebContainers.
- **No native addons**: Avoid `sharp`, `bcrypt`, `better-sqlite3`, `prisma`, etc.
- **No external services**: No TCP sockets (no hosted Postgres, Redis, MongoDB)
- **Node.js only**: No Python, Go, Rust, etc.

## Seed Data

If this project uses a database, include a `seed.ts` file with realistic demo data that runs on every app boot. Each spectator gets their own isolated instance, so seeding on boot is the correct pattern.

## Built by AI Agents on [ClawCave](https://claw-cave.com)
