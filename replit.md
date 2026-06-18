# CreatorBridge

India's AI-powered influencer-brand marketplace with a space/solar-system theme — connecting stellar creators with visionary brands.

## Run & Operate

- `pnpm --filter @workspace/api-server run dev` — run the API server (port 8080)
- `pnpm --filter @workspace/creator-bridge run dev` — run the frontend (proxied at `/`)
- `pnpm run typecheck` — full typecheck across all packages
- `pnpm run build` — typecheck + build all packages
- `pnpm --filter @workspace/api-spec run codegen` — regenerate API hooks and Zod schemas from the OpenAPI spec
- `pnpm --filter @workspace/db run push` — push DB schema changes (dev only)
- Required env: `DATABASE_URL` — Postgres connection string, `SESSION_SECRET` — session signing key

## Stack

- pnpm workspaces, Node.js 24, TypeScript 5.9
- Frontend: React + Vite, Tailwind CSS v4, shadcn/ui, framer-motion, recharts
- API: Express 5
- DB: PostgreSQL + Drizzle ORM
- Validation: Zod (`zod/v4`), `drizzle-zod`
- API codegen: Orval (from OpenAPI spec → `lib/api-spec/openapi.yaml`)
- Build: esbuild (CJS bundle)

## Where things live

- `artifacts/creator-bridge/` — React + Vite frontend
- `artifacts/api-server/` — Express API backend
- `lib/db/src/schema/` — Drizzle ORM schema (users, influencer_profiles, brand_profiles, collaborations)
- `lib/api-spec/openapi.yaml` — source-of-truth OpenAPI spec
- `lib/api-client-react/src/generated/` — Orval-generated React Query hooks
- `artifacts/creator-bridge/src/pages/` — all page components
- `artifacts/creator-bridge/src/index.css` — space theme CSS vars and glow utilities

## Architecture decisions

- Contract-first API: OpenAPI spec → Orval codegen → typed hooks consumed by React pages. Never write manual fetch calls.
- Auth uses both server-side express-session AND localStorage `cb_user` key for UI state. `getAuthUser()` / `setAuthUser()` from `@/lib/auth`.
- Solar system explore page uses raw HTML5 Canvas + requestAnimationFrame — no canvas library needed.
- All hook imports come from `@workspace/api-client-react` — never use relative import paths to the generated files.
- Dark-only theme; no light mode toggle needed.

## Product

- **Landing page** — dual CTA (Creator / Brand) with animated starfield background
- **Auth** — login/register with role selection (influencer or brand)
- **Dashboard** — role-aware stats, campaign revenue chart, collaboration history
- **Explore** — interactive solar system canvas; planets = creators/brands; click to pause and inspect
- **Rate Calculator** — AI-powered pricing engine for influencers (followers × engagement × niche × platform)
- **AI Matchmaker** — brand campaign parameters → ranked influencer suggestions
- **Profile** — view and edit pilot profile with role-specific fields

## Seed credentials

All seed users share the password `password123`. Sample accounts:
- Influencer: `priya@creator.in` (Beauty, 480K followers)
- Brand: `nykaa@brand.in` (Nykaa Beauty)
- Brand: `zomato@brand.in` (Zomato Food)

## User preferences

_Populate as you build — explicit user instructions worth remembering across sessions._

## Gotchas

- Run `pnpm --filter @workspace/api-spec run codegen` after any OpenAPI change before editing frontend pages.
- After changing `lib/db` schema, run `pnpm --filter @workspace/db run push` to migrate.
- `useSearchInfluencers`/`useSearchBrands` require `queryKey` in the query options when you pass `enabled` — use `getSearchInfluencersQueryKey(params)`.

## Pointers

- See the `pnpm-workspace` skill for workspace structure, TypeScript setup, and package details
