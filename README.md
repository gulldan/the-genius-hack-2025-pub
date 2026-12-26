**English** · [Русский](README.ru.md)

# KvadricepsHub · Volunteer shifts

A volunteer can find an event, choose a role and sign up for a particular shift. The organizer sees who has a place and who is waiting. On the day of the event, the coordinator records arrivals, departures and hours worked.

We built this prototype for **The Genius Hack 2025** as Team Kvadriceps (Max and Rustam). The interface is in Russian.

[Presentation · PDF](pres.pdf) · [Slide outline · English](docs/deck.md) · [Route tests](tests/routes.test.ts)

## What happens when a shift fills up?

Imagine two volunteers applying for the last place on a shift with automatic approval.

1. The first volunteer filters [events](src/routes/events.ts) by location, date or skills and chooses a role and shift. The [application handler](src/routes/events.ts#L319-L349) counts confirmed places and approves the application.
2. The second volunteer joins the waiting list. For a shift with spaces left and manual approval, the application would instead stay pending.
3. If the [organizer](src/routes/organizer.ts#L581-L648) withdraws the first approval, the [waiting list logic](src/lib/applications.ts#L64-L90) checks the capacity again and approves the earliest waiting application for that shift.
4. The [coordinator’s screen](src/routes/checkin.ts#L34-L135) tracks attendance. Volunteers can also check in with a QR code.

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
