# Daily Brief — Standalone Personal App

---
## Context
`daily-brief-skill.md` defines a Cowork artifact that pulls Tom's calendar, Notion (My Accounts + GOAL Tasks), and email into a single morning briefing. It only works when Tom is inside Claude Code with the right MCP connectors. This plan ports that skill into a **standalone local web app** Tom can run independently — no Claude Code or Cowork required.

The app reproduces the skill's five sections (Priorities, Meetings, Tasks, New Accounts, Email) and its rolling-artifact ergonomics (one URL, refresh button, click-through to source, visual task checkboxes), but stands alone as a tool.

**Decisions Tom locked in:**
- Local Next.js web app (`npm run dev` → `localhost:3000`)
- Gmail API direct (replaces the skill's Superhuman/email MCP)
- Claude API (model via `ANTHROPIC_MODEL` env var, default `claude-sonnet-4-5`) for priority synthesis
- Manual refresh only (mirrors the skill)

## High-level architecture
```
Browser (localhost:3000)
   │
   ▼
Next.js page (Server Component)
   │  on first load → calls all pulls in parallel, renders
   ▼
Client component (DailyBrief)   ← holds in-memory state, refresh buttons
   │
   │  POST /api/refresh?section=meetings|tasks|accounts|email|priorities|all
   ▼
Next.js API route
   │
   ├─► lib/google.ts     → Google Calendar API
   ├─► lib/google.ts     → Gmail API
   ├─► lib/notion.ts     → Notion API (My Accounts + GOAL Tasks)
   └─► lib/claude.ts     → Anthropic API (priority synthesis)
```

Same hybrid pattern as the skill: data baked in on initial render, refresh button re-fetches.

**Streaming priorities with Suspense**: Wrap `<PrioritiesSection>` in a `<Suspense fallback={<PrioritiesSkeleton />}>` boundary in `page.tsx`. Pass priorities as a Promise (not awaited) so Next.js 15 streams the page shell immediately and injects priorities when the LLM call resolves — typically 1–2s after the other sections are already visible.

## Stack
- **Next.js 15** App Router + TypeScript (matches `client-reporting-tool` and `goal-am-crm`)
- **Tailwind v4** + **shadcn/ui** — use `npx shadcn@canary init` (Tailwind v4 requires the canary channel of shadcn; the stable release does not yet support v4's `@theme` syntax) (Tom's preferred UI stack)
- **APIs**: `googleapis` (Calendar + Gmail), `@notionhq/client`, `@anthropic-ai/sdk`
- **Date math**: `date-fns` + `date-fns-tz` (avoid hand-rolled timezone code)
- **Runtime**: Node 20+, run with `npm run dev`. No deployment — localhost only.
- **Script runner**: `tsx` (dev dependency) — runs `scripts/auth-google.ts` directly without a separate tsconfig or ts-node setup. `package.json` scripts: `"auth": "tsx scripts/auth-google.ts"`.
- **`next.config.ts`**: Must include `serverExternalPackages: ['googleapis', '@notionhq/client']` to prevent Next.js from bundling these Node.js-native packages. Without this, `npm run dev` will fail with a bundler error on first request.

## Project layout
App lives alongside the existing skill spec, in `/Users/tpanos/TProjects/current-projects/daily-brief/app/`:
```
daily-brief/
├── daily-brief-skill.md          (existing, unchanged)
└── app/
    ├── package.json
    ├── next.config.ts
    ├── tsconfig.json
    ├── tailwind.config.ts
    ├── .env.local.example
    ├── .gitignore              # must include: .env.local, .cache/, credentials.json
    ├── README.md
    ├── scripts/
    │   └── auth-google.ts         # one-time OAuth bootstrap CLI
    └── src/
        ├── app/
        │   ├── layout.tsx
        │   ├── page.tsx            # Server Component, kicks off pulls in parallel
        │   ├── globals.css
        │   └── api/
        │       └── refresh/route.ts    # POST handler, ?section=…
        ├── components/
        │   ├── daily-brief.tsx     # top-level Client Component
        │   ├── sections/
        │   │   ├── priorities.tsx
        │   │   ├── meetings.tsx
        │   │   ├── tasks.tsx
        │   │   ├── accounts.tsx
        │   │   └── email.tsx
        │   └── ui/                 # shadcn primitives (Button, Card, Badge, Checkbox)
        ├── lib/
        │   ├── google.ts           # OAuth2 client + token refresh + helpers
        │   ├── notion.ts           # @notionhq/client wrapper
        │   ├── claude.ts           # Anthropic client
        │   ├── dates.ts            # today / tomorrow / 7-days-ago / 48h-ago
        │   └── types.ts            # Meeting, Task, Account, EmailItem, Priority
        └── pulls/
            ├── meetings.ts
            ├── tasks.ts
            ├── accounts.ts
            ├── email.ts
            └── priorities.ts       # Claude synthesis call
```

## One-time setup (Tom does this once)
`README.md` walks through:
1. **Google OAuth** (Calendar + Gmail in one client)
   - Create a project at console.cloud.google.com (or reuse existing)
   - Enable Google Calendar API + Gmail API
   - Create an OAuth 2.0 client of type **Desktop app**, download `credentials.json`, drop in `app/`
   - Run `npm run auth` (uses `tsx` — already installed as a dev dep via `npm install`) — opens browser, completes consent, writes `GOOGLE_REFRESH_TOKEN` into `.env.local`. Scopes requested: `calendar.readonly`, `gmail.readonly`. Reuse the bootstrap pattern from `account-expansion-opportunity-finder` adapted to Node.
2. **Notion**
   - At notion.so/profile/integrations, create an internal integration named "Daily Brief"
   - Share the **My Accounts** and **GOAL Tasks** databases with that integration (Connections menu on each DB)
   - Copy the integration secret → `NOTION_TOKEN`
   - Copy the two database IDs from each DB's URL → `NOTION_DB_ACCOUNTS`, `NOTION_DB_TASKS`
3. **Anthropic**
   - Get key at console.anthropic.com → `ANTHROPIC_API_KEY`
   - Optionally set `ANTHROPIC_MODEL` in `.env.local` (defaults to `claude-sonnet-4-5` in code; override here to switch models without a code change)
4. **Timezone** — Set `TIMEZONE` in `.env.local` to your IANA timezone string (e.g. `America/Chicago`). Used by the calendar and date helpers to anchor "today" correctly.

`.env.local.example` is committed; `.env.local` is git-ignored.

## Daily flow
```
Tom opens browser → localhost:3000
   │
   ▼
src/app/page.tsx (Server Component) runs
   │
   │  Parallel: [meetings, tasks, accounts, email] pulls
   │  priorities Promise passed unawaited → streamed via Suspense
   │
   ▼
Renders <DailyBrief initialData={...}/>  (Client Component)
   │
   ▼
User can click:
  - Refresh All        → POST /api/refresh?section=all
  - Per-section refresh → POST /api/refresh?section=meetings (etc.)
  - Section header     → collapse/expand (local state)
  - Task checkbox      → toggle visual done state (local state, resets on reload)
  - Any row link       → opens source URL in new tab
```

## Section implementations (`src/pulls/`)
### `meetings.ts` — Google Calendar

- Use `googleapis` `calendar.events.list` with `singleEvents: true`, `orderBy: 'startTime'`
- Window: today 00:00 → tomorrow 23:59 in Tom's local TZ (read from `process.env.TIMEZONE` — **do not use** `Intl.DateTimeFormat()` in a Server Component; that returns the Node process timezone, which is UTC on most servers)
- Map each event → `Meeting` with `day`, `start_time` (`h:mma` lowercase), `end_time`, `title`, `is_internal` (heuristic: all attendee emails end in `@goalsolutions.com` or no attendees), `url` (htmlLink)
- Past events on today's date keep `is_done: true` for dimmed rendering

### `tasks.ts` — Notion GOAL Tasks DB

- `databases.query` with filter: `Status` is not `Done` (single condition — avoid complex OR filters that assume schema properties like an `Overdue` tag). Apply due-date filtering and overdue sorting in TypeScript after fetching, not in the Notion query.
- Map each page → `Task` with `title`, `due_date`, `due_label` (computed from due_date vs today), `status`, `linked_account` (from a Relation property), `is_overdue`, `notion_url` (page.url)
- Sort: overdue (most overdue first) → today → tomorrow; within bucket by status

### `accounts.ts` — Notion My Accounts DB

- `databases.query` with filter: `Created` ≥ today − 7 days
- Map each page → `Account` with `name`, `carrier`, `state`, `lob`, `monthly_spend`, `platform`, `created_date`, `days_ago`, `notion_url`, `notes`

### `email.ts` — Gmail API

- `users.threads.list` with `q: "newer_than:2d"` (not `messages.list` — threads.list gives thread IDs directly, avoiding deduplication). For each thread (cap at 50), call `users.threads.get` to read snippet + headers.
- **Categorization** (rule-based, not LLM — keep cheap):
  - `needs_reply`: most recent message in thread is FROM someone else, TO includes Tom, snippet has `?` or imperative verbs (please, can you, need, send, share)
  - `awaiting_them`: most recent message is FROM Tom, > 24h old, no later reply
  - `deadline_flagged`: any message in thread contains keywords (`deadline`, `by EOD`, `by COB`, `today`, `tomorrow`, `ASAP`)
- Skip newsletters, calendar invite confirmations, no-action FYI threads (regex: `noreply`, `unsubscribe`, sender domains in `EMAIL_SKIP_LIST` env)
- Cap at 7 items, sorted by recency-weighted importance
- `thread_url` = `https://mail.google.com/mail/u/0/#inbox/{threadId}`

### `priorities.ts` — Anthropic synthesis

- Call `messages.create` with the model ID from `process.env.ANTHROPIC_MODEL` (default `claude-sonnet-4-5`). Pin the model as an env var so it's easy to update without a code change.
- System prompt is the "good priority candidates" guidance from the skill, condensed
- User prompt is JSON-stringified `{ meetings, tasks, accounts, email_items, today, tomorrow }`
- Tool use with a single tool `submit_priorities` that takes `priorities: { headline, why, sources[] }[]` (max 3) — this guarantees structured output
- If Claude returns 0 items, render the `Quiet day — no urgent priorities.` empty state
- Cache the result on `.cache/priorities-{date}.json` so opening the page twice in one day doesn't re-charge — invalidate when `Refresh All` is clicked or when the priorities section's own refresh button is clicked (both routes delete the cache file before re-running synthesis). Ensure `.cache/` is listed in `.gitignore` so date-keyed JSON files are never committed.

## UI design
- Single page, no routing
- Header: date label, GOAL blue accent strip, Refresh All button, "Last refreshed Xm ago" timestamp
- Each section is a `<Card>` with collapsible header (chevron toggles a `data-collapsed` attr that animates `max-height`)
- shadcn `<Badge>` for chips: `internal`, `overdue`, `needs_reply`, `awaiting_them`, `deadline_flagged`
- Colors (from Tom's brand memory): primary `#077BE5`, dark `#00172D`, teal accent `#3AEECA`, overdue `#dc2626`. (Note: the skill markdown says `#0479DF` for the blue — defer to Tom's brand memory `#077BE5` since that's the canonical value.)
- Typography: system font stack, body 14–15px, headings via shadcn defaults
- No emojis. Compact density. Empty states muted gray italic, copy lifted verbatim from the skill ("No open tasks for today or tomorrow.", etc.)
- Tailwind v4 `@theme` tokens — match Tom's `tomstools.ai` design system pattern from his website project
- **Refresh button states**: Each section's refresh button enters a disabled + spinner state immediately on click and re-enables when the fetch resolves or rejects. This prevents double-submit and provides feedback during the pull.
- **Section error state**: When a pull returns `{ error }`, the section renders an inline amber banner (`bg-amber-50 border-amber-200`) with the error message and a "Retry" button. Errors in one section never affect the others.

## Refresh flow (`src/app/api/refresh/route.ts`)

```ts
POST /api/refresh?section=meetings|tasks|accounts|email|priorities|all
→ runs the matching pull(s)
→ returns JSON (the same shape as initial render)
→ client merges into local state and re-renders
```

For `all`, run the four data pulls in parallel, then `priorities` after they resolve. Errors per-section don't fail the others — return `{ data, error }` per section.

## Critical files to create
| File | Purpose |
|------|---------|
| `app/next.config.ts` | Must include `serverExternalPackages: ['googleapis', '@notionhq/client']` — without this, Next.js will attempt to bundle these Node-native packages and fail at runtime |
| `app/scripts/auth-google.ts` | One-time CLI: opens consent URL, captures code, writes refresh token to `.env.local` |
| `app/src/lib/google.ts` | OAuth2 client factory using stored refresh token; must call `oauth2Client.setCredentials({ refresh_token: process.env.GOOGLE_REFRESH_TOKEN })` — googleapis will auto-refresh the access token on each request. Exports `calendarClient()`, `gmailClient()`. |
| `app/src/lib/notion.ts` | `@notionhq/client` wrapper with typed property accessors (`getTitle`, `getDate`, `getStatus`, `getRelation`) |
| `app/src/lib/claude.ts` | Anthropic client + `synthesizePriorities()` using tool use for structured output |
| `app/src/lib/dates.ts` | Pure functions: `today()`, `tomorrow()`, `sevenDaysAgo()`, `fortyEightHoursAgo()`, `formatRelative(date)` |
| `app/src/lib/types.ts` | TypeScript interfaces matching the JSON shapes in the skill |
| `app/src/pulls/*.ts` | Five pull functions, one per section |
| `app/src/app/page.tsx` | Server Component: `Promise.all` four data pulls, pass to `<DailyBrief>`; pass priorities as an unawaited Promise to a Suspense-wrapped `<PrioritiesSection>` |
| `app/src/app/api/refresh/route.ts` | POST handler dispatching by `?section=` query param |
| `app/src/components/daily-brief.tsx` | Client Component: state, refresh buttons, collapse, checkboxes |
| `app/src/components/sections/*.tsx` | Five section renderers, presentational only |
| `app/.env.local.example` | Documents required env keys: `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`, `GOOGLE_REFRESH_TOKEN`, `NOTION_TOKEN`, `NOTION_DB_ACCOUNTS`, `NOTION_DB_TASKS`, `ANTHROPIC_API_KEY`, `ANTHROPIC_MODEL`, `TIMEZONE=America/Chicago` (set to your IANA TZ) |
| `app/README.md` | Setup walkthrough (the three steps under "One-time setup") |

## Verification
#### End-to-end smoke test once built:
1. `cd app && npm install`
2. `npm run auth` — Google OAuth completes, `.env.local` populated
3. Fill in Notion + Anthropic keys + DB IDs in `.env.local`
4. `npm run dev` — open `localhost:3000`
5. Confirm five sections render with real data; no section is empty due to a parser bug (the skill flags this — empty section with no error means the parser is wrong)
6. Click each section's refresh button — data re-pulls without page reload
7. Click "Refresh All" — all five sections re-pull, priorities re-synthesize
8. Click a meeting / task / account / email row — opens the source in a new tab
9. Toggle a task checkbox — line-through applied; reload page — checkbox resets (intentional v1 behavior)
10. Collapse / expand a section — animates correctly

## Out of scope for v1 (deliberate, mirrors the skill)
- Writing back to Notion (real task status changes)
- Persisting checkbox state across reloads (no DB or localStorage in v1)
- Auto-refresh on a timer or cron
- Multi-day navigation (anchored to today + tomorrow)
- Sending email drafts or scheduling meetings from the brief
- Deploying to Vercel — localhost only. (Could be added later, but Gmail/Calendar OAuth in a deployed app means putting Tom's refresh token on a server, which v1 avoids by staying local.)