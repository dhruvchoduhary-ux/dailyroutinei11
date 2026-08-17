# Daily Routine Tracker

A full-stack **Daily Routine Tracker** web application for building habits,
tracking daily completion, and visualizing consistency over time.

> **Note on the stack.** This project runs on **Next.js (App Router) + PostgreSQL
> via Drizzle ORM** rather than the originally-requested Vite + Express + MongoDB
> stack — this matches the platform runtime where the app is deployed. The
> feature set and architecture (client components + JSON API routes + a typed
> data layer) are equivalent to the requested React + REST + DB structure.

## Features

- **Dashboard & Summary** — animated progress ring showing today's completion %,
  current streak, longest streak, active days, and today's date.
- **Task / Routine Management** — add, edit, and soft-delete routines.
- **Categorization** — Morning, Afternoon, Evening, Health, Work.
- **Frequency & reminders** — Daily, Weekdays, or Specific days, plus a daily
  reminder time.
- **Daily tracking** — interactive checkboxes that update progress instantly
  (optimistic UI + server sync).
- **Streak & analytics** — GitHub-style contribution heatmap over a rolling
  window.
- **UI/UX** — modern, mobile-responsive, light/dark mode (class-based Tailwind).

## Project Structure

```
src/
├── app/
│   ├── layout.tsx                 # Root layout + theme init script
│   ├── page.tsx                   # Server page → renders <TrackerApp/>
│   ├── globals.css                # Tailwind import + dark-mode variant + keyframes
│   └── api/
│       ├── routines/route.ts      # GET (list) & POST (create) routines
│       ├── routines/[id]/route.ts # PATCH (update) & DELETE (soft-delete)
│       ├── completions/route.ts   # POST toggle a day's completion
│       └── dashboard/route.ts     # GET aggregated summary + heatmap
├── db/
│   ├── index.ts                   # Drizzle client (node-postgres)
│   └── schema.ts                  # tables: routines, completions
├── lib/
│   ├── calendar.ts                # Date keys, frequency/scheduling helpers
│   ├── analytics.ts               # Streak + heatmap math (pure functions)
│   ├── id.ts                      # UUID helper
│   └── types.ts                   # Shared client-side types
├── hooks/
│   ├── useTheme.ts                # Light/dark mode toggle (localStorage)
│   └── useTrackerData.ts          # Data fetching + optimistic mutations
└── components/
    ├── TrackerApp.tsx             # Main app shell / composition
    ├── ProgressRing.tsx           # Animated completion ring
    ├── SummaryCards.tsx           # Streak / longest / active-days cards
    ├── Heatmap.tsx                # GitHub-style contribution graph
    ├── RoutineCard.tsx            # Routine row + completion checkbox
    ├── RoutineForm.tsx            # Add/edit modal form
    └── icons.tsx                  # Inline SVG icon set
```

## Data Model (PostgreSQL / Drizzle)

### `routines`
| Column       | Type      | Notes                                             |
| ------------ | --------- | ------------------------------------------------- |
| `id`         | varchar   | PK (UUID)                                         |
| `title`      | text      | Routine name                                      |
| `description`| text      | Optional                                          |
| `category`   | text      | `morning` / `afternoon` / `evening` / `health` / `work` |
| `frequency`  | text      | `daily` / `weekdays` / `specific`                |
| `daysMask`   | integer   | Bitmask (bit 0 = Mon) for `specific` frequency    |
| `reminderTime`| varchar  | `"HH:mm"`                                         |
| `sortOrder`  | integer   | Display ordering                                  |
| `deletedAt`  | timestamp | Soft-delete flag (null = active)                  |
| `createdAt` / `updatedAt` | timestamp | Audit  |

### `completions`
| Column     | Type    | Notes                                        |
| ---------- | ------- | -------------------------------------------- |
| `id`       | varchar | PK                                           |
| `routineId`| varchar | FK → routines.id (cascade delete)            |
| `date`     | varchar | `"YYYY-MM-DD"` local date key               |
| `completed`| boolean | Completion status                            |
| `createdAt`| timestamp | Audit                                     |

A unique index on `(routine_id, date)` enforces one completion per routine per day.

## API Routes

| Method | Path                   | Description                                  |
| ------ | ---------------------- | -------------------------------------------- |
| GET    | `/api/routines`        | Active routines + `completedToday` flag      |
| POST   | `/api/routines`        | Create a routine                             |
| PATCH  | `/api/routines/:id`    | Update a routine                             |
| DELETE | `/api/routines/:id`    | Soft-delete (sets `deletedAt`)               |
| POST   | `/api/completions`     | Toggle (or set) completion for a date        |
| GET    | `/api/dashboard`       | Summary (progress, streaks) + heatmap data   |

## Development

```bash
# install dependencies
npm install

# run the database schema
npx drizzle-kit push

# (optional) seed sample data
npx tsx scripts/seed.ts

# start dev server
npm run dev
```

## Design Notes

- **Soft delete** preserves history so streaks and the heatmap remain accurate
  after a routine is removed.
- **Date keys** use local `"YYYY-MM-DD"` strings (not UTC timestamps) so "today"
  always matches the user's wall-clock day.
- **Optimistic UI** flips checkboxes instantly and reconciles with the server,
  keeping the progress ring feel responsive.
- **Dark mode** uses Tailwind v4's `@custom-variant dark` + a localStorage-backed
  toggle with a pre-hydration inline script to avoid flash.
