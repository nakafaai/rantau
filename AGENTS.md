# Rantau Agent Guide

Build for longevity. Keep the product direct, typed, accessible, and easy to verify.

## Stack

- Package manager: Bun 1.4
- Monorepo: Turborepo
- Frontend: Next.js 16, React 19, Tailwind CSS 4, HeroUI React v3
- Backend: Convex with official components first
- Auth: Convex Auth
- Domain programs: Effect v4
- Internationalization: English and Indonesian through next-intl
- Tests: Vitest and Playwright
- Formatting and linting: Ultracite and Biome

## Architecture

- `apps/www` owns routes and browser interaction.
- `packages/backend` owns Convex schema, functions, auth, and installed Convex components.
- `packages/design-system` owns the HeroUI theme, fonts, and shared visual tokens.
- Application code imports interactive primitives directly from `@heroui/react` and uses the checked-in HeroUI documentation described below.
- `packages/domain` owns Effect schemas, branded values, policies, and deterministic projections.
- `repos/effect` is read-only vendored reference source. Never import application code from it.
- Same-workspace imports use `@/*`. Cross-workspace imports use `@repo/*`.
- Hand-written imports never use relative paths or explicit `.js` or `.ts` extensions.
- Folder and file names use one capability word where possible and never exceed two words.

Read `CONTEXT.md` before changing domain language. Read relevant ADRs before structural work.

## Quality

- Hand-written TypeScript modules target 300 non-JSDoc lines or less, with an organization-wide hard limit of 500 non-JSDoc lines (excluding generated files). Before splitting a module, identify its Module, Interface, Implementation, Seam, Depth, Leverage, and Locality, and decompose by real capability into deep modules that pass the deletion test rather than cutting files mechanically.
- Prefer direct control flow, early returns, schema-derived types, and domain-owned modules.
- Do not add `any`, broad casts, generic errors, silent fallbacks, pass-through modules, or generic helper folders.
- Every expected failure uses a tagged Effect error or an explicit Convex error at the framework seam.
- Every named hand-written function and method has a concise JSDoc contract.
- Use the deletion test before adding a module. A module must concentrate real complexity.

## Convex

- Prefer an official Convex component before custom infrastructure.
- Use object-form Convex functions with both `args` and `returns` validators.
- Use indexes for every query path. Never use an unbounded `.collect()` on a growing table.
- Public functions exist only for direct client calls. Everything else is internal.
- Use Convex storage, realtime queries, search indexes, scheduler, and workflows rather than parallel infrastructure.
- Keep secrets only in Convex environment variables. Never commit or log them.

## Effect v4

- Effectful domain capabilities start with Schema contracts and tagged errors.
- Export named `Effect.fn` programs.
- Run Effects only at browser event, Convex action, CLI, script, or test seams.
- Inspect `repos/effect` before writing or reviewing unfamiliar Effect patterns.
- Read `repos/effect/LLMS.md` and `repos/effect/.agents/AGENTS.md` before Effect work.

## UI

- Use HeroUI v3 primitives and compound APIs before writing custom visual markup.
- Never add shadcn, Base UI, Radix UI, or a pass-through wrapper around a HeroUI primitive.
- Use `onPress` for HeroUI interactions and preserve native Next.js links for routing.
- Keep one primary action per page.
- Preserve the calm Rantau shell, readable density, visible focus, and responsive sidebar.
- Verify changed UI in a real browser at desktop and mobile widths.

## Verification

Run the smallest useful check first, then expand:

1. `bun run format`
2. `bun run lint`
3. `bun run typecheck`
4. `bun run test`
5. `bun run build`
6. Browser acceptance for the core journey

Before completion, audit Git state, task-owned processes, temporary files, deployments, browser tabs, branches, worktrees, stashes, and generated artifacts.

## HeroUI documentation

For HeroUI component, styling, or migration work, search `.heroui-docs/react` and read the relevant component guide or demo before choosing an API. The checked-in documentation matches this project; use its current v3 examples.
