# Basket Production

Assign broadcast crews and spot scheduling conflicts.

**[Get started](#getting-started)** · [Español](docs/README.es.md) · [Contact](https://github.com/Santiagoc57/DashboardBasketpass/issues/new?title=Contact%20%7C%20Basket%20Production) · [![CI](https://github.com/Santiagoc57/DashboardBasketpass/actions/workflows/ci.yml/badge.svg)](https://github.com/Santiagoc57/DashboardBasketpass/actions/workflows/ci.yml)

**Try it.** Use a test Supabase project and two fictional broadcasts. Assign the same person to overlapping time slots to check conflict detection before importing a real schedule.

<img src="docs/assets/social-preview.png" width="480" alt="Basket Production · Live sports · Operations">

**Basket Production** replaces the shared spreadsheet a broadcast team uses to plan a season. Every game is a record
with its kickoff, league, production mode and crew; the grid shows the whole day or month at a glance, conflicts are
detected automatically, and every change is audited. Crew members get a mobile page with only *their* day.

## Features

| Feature | Description |
| --- | --- |
| **Schedule grid** | Day or month view with search and filters by league, mode, status and owner. |
| **Game detail** | Edit the base data, assign people by role, see the change history and **overlap conflicts** (`kickoff + duration`). |
| **People and roles** | Create, edit and remove crew and roles; each person can be linked to a login by email or name. |
| **My day** (`/mi-jornada`) | A mobile-first page for collaborators with only the games they work. |
| **Reports and incidents** | One closing report per game and any number of technical incidents, with PDF export (jsPDF). |
| **Teams** | Clubs, venues and contacts, with team logos. |
| **AI assist** | Gemini helps fill sections, read metrics from a screenshot (speed tests, stream stats) and suggest people. Model and key are set in Settings. |
| **Share** | A dynamic Google Calendar link and a "GROUP" panel to copy the crew message or open WhatsApp. |
| **Audit log** | SQL triggers on `matches`, `people`, `roles` and `assignments` write to `audit_log`. |
| **Row-level security** | Roles `admin`, `editor`, `coordinator`, `collaborator` and `viewer`, enforced in Postgres. |
| **CSV import** | Bring an existing spreadsheet: typical columns map automatically and the rest become roles. |

## How it works

```mermaid
flowchart LR
  user["Producer / crew<br/>desktop or phone"] --> next["Next.js 16 App Router<br/>server components + actions"]
  next -->|"@supabase/ssr"| sb[("Supabase<br/>Postgres · Auth · RLS")]
  sb --> audit["audit_log<br/>(SQL triggers)"]
  next -->|"/api/ai/*"| gem["Google Gemini<br/>(your key)"]
  csv["CSV spreadsheet"] -->|"npm run import:csv"| sb
  next --> cal["Google Calendar link<br/>WhatsApp message"]
```

If environment variables are missing, the app shows a setup panel instead of failing the build.

## Getting started

```bash
git clone https://github.com/Santiagoc57/DashboardBasketpass.git
cd DashboardBasketpass
npm install
cp .env.example .env.local
```

Fill these variables (names only; never commit values):

| Variable | What it is |
| --- | --- |
| `NEXT_PUBLIC_SUPABASE_URL` | your Supabase project URL |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | the public anon key |
| `SUPABASE_SERVICE_ROLE_KEY` | server-only service key |
| `NEXT_PUBLIC_APP_TIMEZONE` | e.g. `America/Bogota` |
| `NEXT_PUBLIC_APP_URL` | e.g. `http://localhost:3000` |
| `PORTAL_GEMINI_API_KEY` (optional) | server-side Gemini key for the AI assist (it can also be set in Settings) |

Then, in Supabase, run the migrations in `supabase/migrations/` in order and `supabase/seed.sql`. Invite a user in
Supabase Auth and make it an admin:

```sql
update public.profiles set role = 'admin' where id = '<AUTH_USER_ID>';
```

Start it:

```bash
npm run dev
```

### Import a CSV

```bash
npm run import:csv -- ./schedule.csv                  # default time zone
npm run import:csv -- ./schedule.csv America/Bogota   # explicit time zone
```

Columns such as `Día`, `Hora`, `Liga`, `Producción`, `Partido`, `Local`, `Visitante`, `Responsable` and
`Observaciones` are mapped; every other column is treated as a role.

## Routes

| Route | Page |
| --- | --- |
| `/login` | sign in |
| `/grid` | schedule grid |
| `/match/[id]` | game detail |
| `/mi-jornada` | my day (mobile) |
| `/people`, `/roles`, `/teams` | crew, roles and teams |
| `/reports`, `/incidents` | reports and incidents |
| `/settings`, `/support` | settings and help |
| `/api/health` | health check |

## Project structure

```text
src/app/          routes: (auth), (dashboard), api/ (ai, matches, health, team-logo…)
src/components/   grid, match, people, teams, reports, incidents, collaborators, ai, ui
src/lib/          Supabase clients, data access, env validation
supabase/         SQL migrations and seed
tools/import/     CSV importer
docs/             production sheet, roadmap, collaborator portal (Spanish)
```

## Quality

```bash
npm run lint
npm run typecheck
npm run check      # lint + typecheck + build
```

CI runs on every push and pull request. See [CONTRIBUTING.md](CONTRIBUTING.md), [CHANGELOG.md](CHANGELOG.md) and the
[roadmap](docs/roadmap.md).

## Roles

| Role | Can |
| --- | --- |
| `admin` | everything |
| `editor` | general operational editing |
| `coordinator` | operational editing without global admin |
| `collaborator` | *My day* and temporary operational editing |
| `viewer` | read only |

## Contact and contributions

Interested in Basket Production or a collaboration? [Feel free to contact me on GitHub](https://github.com/Santiagoc57/DashboardBasketpass/issues/new?title=Contact%20%7C%20Basket%20Production).

[Report a bug](https://github.com/Santiagoc57/DashboardBasketpass/issues/new?template=bug.md) or [suggest a feature](https://github.com/Santiagoc57/DashboardBasketpass/issues/new?template=feature.md). For a first contribution, try the setup guide and send a correction for any step that was unclear.

Issues are public. Leave out personal data and credentials. If this helped, consider a star or [explore my other projects](https://github.com/Santiagoc57?tab=repositories).
