**English** · [Русский](README.ru.md)

# KvadricepsHub · Volunteer shifts

Volunteers choose an event, a role and a shift. At this family festival, there’s one spot left for the morning games. The 1 pm shift is full, with two people on the waiting list.

![Russian shift selector for a festival host. Seven of eight places are taken in the morning, all six in the afternoon and two of four in the evening.](docs/preview/shifts.png)

*The event page uses a local demo database with fictional sign-ups. The interface is in Russian.*

If the organizer cancels a confirmed place, the [first person on that shift’s waiting list](src/lib/applications.ts#L64-L90) gets it. On the day, [coordinators](src/routes/checkin.ts#L34-L135) record arrivals, departures and hours worked.

Max and Rustam built this prototype as Team Kvadriceps for **The Genius Hack 2025**.

## Try a fresh demo

Use Git, Bun and a shell with `mktemp` and `tar`. Run this from the root of a local clone. It copies the application and the compiled styles to a temporary directory and creates a fresh SQLite database there. The [demo data script](scripts/seed.ts) clears existing records when rerun, so keep it separate from any working database.

```bash
(
  set -eu
  demo=$(mktemp -d)
  git archive -o "$demo/app.tar" HEAD package.json bun.lock tsconfig.json src scripts public
  cd "$demo"
  tar -xf app.tar
  unset TELEGRAM_BOT_TOKEN TELEGRAM_BOT_USERNAME
  bun install --frozen-lockfile
  bun run seed
  NODE_ENV=test PORT=3000 bun run dev
)
```

Open [the event list](http://localhost:3000/events) and select an event to see the available shifts. Test mode skips the scheduled reminder job. Use an isolated development environment with fictional details. The prototype includes demo accounts and is intended for local evaluation.

## How it fits together

[Bun and Elysia](src/server.ts) handle requests. [Eta templates](src/views/) render the HTML, htmx updates parts of the page and Tailwind supplies the styles. The [database schema](src/sql/ddl.sql) connects events to roles and shifts, then links each application to its attendance record.

[Presentation · PDF](pres.pdf) · [Slide outline · English](docs/deck.md) · [Route tests](tests/routes.test.ts)
