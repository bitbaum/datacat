# AGENTS.md - DataCat

<!-- fleet:rules:begin — generated from bitbaum/fleet templates/agent-rules.md; edit it there, not here -->

## Org rules

Read `bitbaum/fleet` `AGENTS.md`, `SHARED.md` and the registers it names before
inventing a host, a name, a page or a shared behaviour. Do not copy their facts
into this file.

- **Packages first.** If a `@bitbaum/*` package (or `bip-kit`, `limitkit`,
  `threadkit`, `ai-forms`) already does it, use it and fix a defect in the
  package, not in this app. Every chat is `@bitbaum/chatkit`, every search box
  `@bitbaum/searchkit`, every chart `@bitbaum/chartkit`, accounts
  `@bitbaum/accountkit`, model calls `@bitbaum/ai-kit`. Review this product's
  `package-plan.json` before building anything. When a second product needs
  what one product built (a map, a globe, a calculator), extract it into a
  package before writing the second copy.
- **The experience belongs to the package.** Anywhere a person types words
  there is a microphone (`@bitbaum/chatkit`: `Composer`, `DictationField`);
  articles are `@bitbaum/writingkit/react`, comments are chatkit's
  `CommentThread`, header, menu, tab bar and footer are `@bitbaum/sitekit`.
  Apps own brand, words and backend, not the behaviour or the layout. If a
  component cannot do what the product needs, extend the package in the same
  session (fleet `AGENTS.md`, "The experience belongs to the package").
- **A gap is a task, not an answer.** Never end the work, or a reply, at "not
  supported" or "not available". When a source cannot be read or a case does
  not fit the model, find another way (another format or publisher, the
  official tool measured, the model extended) and do it. What truly cannot be
  done yet is tracked with its plan, never presented as a limit of the product.
- **Work from the plan, and keep it true** (the owner, 2026-12-26). The plan is
  `docs/prd/<name>/PRD.md` where there is one, else `ROADMAP.md`. Read it
  before you start; with Loki's tools connected, `loki_plan_read` shows it with
  the owner's newest changes. In the same pull request, tick what you finished
  and write in what was decided or added. End a commit message with
  `PRD: <item ID>` where the item has one, or `PRD: none, <why>`. Loki lists
  what was built and is in no plan.
- **We improve as we work.** Every session leaves the system better at the
  next one. When something fails, fix the cause where it lives (package,
  template, check, prompt, these rules) and add the check that would have
  caught it. Before building what a lab already ships (Claude, ChatGPT, Grok,
  Gemini, Cursor), study how theirs works and take the good parts. Write what
  the next agent needs where it will read it, dated (fleet `AGENTS.md`, "We
  improve as we work").
- **We only pay when somebody pays us** (the owner, 2026-12-23). A person's own
  AI key pays for itself: we are the plumbing. A subscriber's models are paid
  out of what they paid, never more. Everybody else gets free models and a
  clear offer to subscribe or bring a key. No spending on free users, tools or
  ads until the owner sets a loss budget in the back office
  (`@bitbaum/adminkit/spend`, `AiMoney`); do not propose any. Never write a
  second set of these limits in an app (fleet `AGENTS.md`, "Money").
- **Every page leads to an action.** What a reader learns, they can act on
  from the same screen: file, pay, apply, compare, ask, contact.
- **One shape per kind.** Things of the same kind look the same and sit in the
  same place (fleet `AGENTS.md`, "One shape per kind").
- **Designed, not generated.** Before building or restyling a screen, follow
  the `bitbaum-design` skill in `@bitbaum/design-tokens` (from 1.8.0:
  `.claude/skills/bitbaum-design` after `pnpm exec design-tokens-skill`, or
  `node_modules/@bitbaum/design-tokens/skills/bitbaum-design/SKILL.md`): one
  art direction, built on the tokens, then screenshotted with its `look.mjs`
  and fixed until it holds up. A visual pull request carries its screenshots.
- **GitHub Actions is CI and deploy** (decided 2026-12-23). Checks and deploys
  run on GitHub Actions. Gitea is an optional mirror.
- **One big PR per deployable unit.** Batch related work. Merge only when
  checks are green and the PR has no hold label. No duplicate CI runs. Open a
  non-draft pull request and leave it. Never merge by hand, through the merge
  API, with `--auto` or with an admin bypass. Never force-push a shared
  branch. Never use `--no-verify`.
- **Open source by default.** Existing public repos stay public. Private data
  (legal case, finances, other people's details, secrets) never goes in a repo.
- **Nothing made up.** A fact on a page or in a doc needs a source that was
  opened; where there is none, the line is removed or softened. A gap is
  filled with sourced data, never with a guess.
- **Bitcoin orange is for Bitcoin and top-of-funnel actions only.**
- **No model identifier** in anything pushed to a repository.
- Before you finish, run `node <fleet>/scripts/ci/docs-truth-audit.mjs --dir .`:
  the same check the sweep runs on every pull request.

<!-- fleet:rules:end -->

> Universal guide for AI coding agents (Claude, Codex, Gemini, Cursor)

## Project Overview

**DataCat** is a universal AI-powered data capture platform. Custom forms → AI analysis → Action delivery.

| Aspect | Details |
|--------|---------|
| Type | Full-stack web application |
| Frontend | Next.js 16, React 19, TypeScript, Tailwind, Zustand |
| Backend | Express.js, tRPC, Prisma |
| Database | PostgreSQL, Redis |
| AI | Multi-LLM (OpenAI, Claude) |
| Deployment | Docker (self-hosted on the Hetzner box behind Caddy) |

## Quick Commands

```bash
# Development (both servers)
pnpm run dev
# Frontend: http://localhost:3000
# Backend: http://localhost:5001

# Individual services
pnpm run dev:frontend
pnpm run dev:backend

# Testing
pnpm test              # Vitest unit suite (frontend + backend)
pnpm run test:e2e      # Playwright E2E (needs both servers + DB)
pnpm run test:e2e:ui   # Playwright interactive mode

# Docker
pnpm run docker:dev    # Full stack
pnpm run docker:down   # Stop

# Rebranding
./scripts/dev/rebrand.sh medical
./scripts/dev/rebrand.sh custom "MyApp" "tagline"
```

## Project Structure

```
datacat/
├── frontend/               # Next.js application
│   ├── src/
│   │   ├── app/           # App Router pages
│   │   ├── components/    # React components
│   │   ├── stores/        # Zustand state
│   │   └── lib/           # Utilities
│   └── package.json
├── backend/                # Express API (flat layout — no src/)
│   ├── routes/            # API endpoints
│   ├── services/          # Business logic
│   ├── middleware/        # Auth, validation
│   ├── prisma/            # Database schema
│   └── package.json
├── docs/                   # Documentation
├── scripts/                # Dev tools, rebranding
└── package.json            # Root orchestration
```

## Accounts

Sign-in runs on `@bitbaum/accountkit` (`frontend/src/server/auth/runtime.ts`):
email and password, the emailed sign-in link, passkeys, two-step codes,
recovery, "Weiter mit OrangeCat" and the shared sign-in, each shown once its
env is set (`RESEND_API_KEY`, `ORANGECAT_OAUTH_*`, `SIGNIN_*`). Its tables
carry the `auth_` prefix beside the product's own `users`; the shared user id
is `users.id`. AccountKit reaches them through Drizzle; everything else stays
Prisma. The pages are `/login`, `/register` and `/account`; client components
read the person, the API token and the offered methods from `useAuth()`
(`/api/account`). `/api/v1/*` accepts the session cookie or that token.

The Prisma migration `20261101120000_accountkit_accounts` imported every
earlier person under their id: the bcrypt / `$bs1$` hash and the OrangeCat
link. It is re-runnable. `frontend/scripts/accounts/rehearse.sh` replays it
twice on a throwaway database and checks Prisma sees no drift;
`.github/workflows/browser-smoke.yml` runs that and
`frontend/scripts/accounts/journey.mjs` on every pull request.

## Code Style Guidelines

### Frontend (TypeScript/React)
```typescript
// Zustand store pattern
import { create } from 'zustand';

interface FormStore {
  forms: Form[];
  addForm: (form: Form) => void;
}

export const useFormStore = create<FormStore>((set) => ({
  forms: [],
  addForm: (form) => set((state) => ({ 
    forms: [...state.forms, form] 
  })),
}));
```

### Backend (Express/tRPC)
```typescript
// tRPC router pattern
import { router, publicProcedure } from '../trpc';
import { z } from 'zod';

export const formRouter = router({
  create: publicProcedure
    .input(z.object({ name: z.string() }))
    .mutation(async ({ input, ctx }) => {
      return ctx.prisma.form.create({ data: input });
    }),
});
```

## Key Patterns

### 1. White-Label Rebranding
All brand references use environment variables:
```typescript
// Use this pattern
const brandName = process.env.NEXT_PUBLIC_BRAND_NAME || 'DataCat';

// NOT this
const brandName = 'DataCat'; // Hardcoded = bad
```

### 2. Type-Safe API (tRPC)
Types are shared automatically between frontend/backend.

### 3. Form Builder
Dynamic form creation with validation schemas.

## Design System

**File**: `frontend/src/app/globals.css` — SSOT for all design tokens.
**Tailwind config**: `frontend/tailwind.config.ts`
**UI library**: No component library (no shadcn, no Radix UI). Plain Tailwind + custom CSS utilities.

### CSS Custom Properties (from `globals.css`)

```css
:root {
  --background: #ffffff;   /* light mode */
  --foreground: #171717;   /* light mode */
}

@media (prefers-color-scheme: dark) {
  :root {
    --background: #0a0a0a;
    --foreground: #ededed;
  }
}
```

Only two semantic tokens are currently defined. `body` also uses `var(--font-geist-sans)` (set via Next.js font loader).

### Tailwind Config

The two CSS vars are correctly mapped — no literal hex values in config:
```ts
colors: {
  background: 'var(--background)',
  foreground: 'var(--foreground)',
},
fontFamily: {
  sans: ['var(--font-geist-sans)', 'system-ui', 'sans-serif'],
  mono: ['var(--font-geist-mono)', 'monospace'],
},
```

### Known Violations in `globals.css` (fix when touching UI)

Several utility classes in `globals.css` contain hardcoded hex values that should become CSS vars:

| Class | Hardcoded value | Should become |
|-------|----------------|---------------|
| `.focus-enhanced:focus-visible` | `#6366f1` | `--color-focus-ring` |
| `.gradient-mesh` | `#667eea`, `#764ba2` | `--color-gradient-start`, `--color-gradient-end` |
| `.gradient-mesh-alt` | `#f093fb`, `#f5576c` | `--color-gradient-alt-start`, `--color-gradient-alt-end` |
| `.skeleton` (light) | `#f0f0f0`, `#e0e0e0` | `--color-skeleton-base`, `--color-skeleton-shine` |
| `.skeleton` (dark) | `#374151`, `#4b5563` | `--color-skeleton-base-dark`, `--color-skeleton-shine-dark` |

### SSOT Rule

All design tokens live in the main CSS file only. Tailwind config MUST reference CSS vars (`'var(--name)'`), never literal values. Components MUST use semantic Tailwind classes, never arbitrary values like `bg-[#hex]`.

**Violations to fix when touching UI:**
- `bg-[#hex]` / `text-[#hex]` in className → CSS var + semantic class
- `style={{ color: '#hex' }}` → CSS var + className
- Literal hex in tailwind.config → `'var(--color-name)'`
- Same token defined in 2+ files → consolidate to main CSS file

**Audit:** `grep -r '\[#' src/` — every result is a violation.

## Don't

- Hardcode brand names or colors
- Mix Prisma queries in route handlers (use services)
- Skip database migrations
- Commit .env files or API keys
- Add frontend deps to backend or vice versa

## Pre-Commit Checklist

- [ ] `pnpm run lint` passes
- [ ] `pnpm test` passes
- [ ] Database migrations applied if schema changed
- [ ] Brand names use environment variables
- [ ] No hardcoded credentials

---

**Last Updated**: 2026-09-04
