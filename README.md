# Scheduler

A timetable for a college department. It shows where each class is, what each teacher is doing, and which rooms are free.

`Next.js` `React` `TypeScript` `Tailwind CSS` `shadcn/ui` `Convex` `React Big Calendar` `Vercel Cron`

**[Demo](https://scheduler-liard-nine.vercel.app)**

![Weekly timetable of a classroom](docs/screenshots/room.webp)

[What was built](#what-was-built) · [Tech stack and why](#tech-stack-and-why) · [Decisions](#decisions-worth-explaining) · [Limits](#limits) · [Run it](#run-it-locally)

## The problem

A printed timetable answers "where is my class?" but not "which lab is free at two?" or "who is teaching now?". It also goes out of date as soon as someone moves a lecture. Scheduler stores the timetable as data, so all three are a search.

## What was built

```mermaid
flowchart LR
  A[Add a class] --> R[Regular timetable]
  O[Add a one-off event] --> W[This week]
  C[Daily job] -->|copies| W
  R --> C
  W --> F[Free rooms]
```

- **Timetables** for every classroom and teacher, by week or day.
- **Free rooms.** Pick a day and see the empty slots of each room between 08:00 and 18:00.
- **Booking.** After you choose a type and time, only rooms that match and are free are offered.
- **One-off events**, such as an extra lecture, that leave the regular timetable alone.

![Free slots of each room](docs/screenshots/vac.webp)

**How free slots are found:** the day's events for a room are sorted by start time. Walking through them in order, every space between the end of one and the start of the next is a free slot.

**How clashes are avoided:** two events overlap when each starts before the other ends. A room with any overlap isn't offered.

## Tech stack and why

| Technology | What it does here | Why it fits |
|---|---|---|
| **Convex** | Database and server functions | Queries are TypeScript functions beside the data, so there is no separate API to write or host |
| **Next.js, TypeScript** | Pages, forms and the job's address | Convex generates types from the schema, so a changed field shows up as an error in the pages |
| **React Big Calendar** | Week and day views | Overlaps, time axes and event sizes are hard to get right by hand |
| **Vercel Cron** | Rebuilds the week | One line of settings on the platform that already hosts the app |
| **Tailwind CSS, shadcn/ui** | Interface | Ready-made forms, drawers and tables that can be edited in the project |

## Decisions worth explaining

- **Two tables instead of one.** The regular timetable rarely changes, and the current week often does. Keeping them apart means a one-off event can't damage the permanent schedule, and a clean week is always one copy away.
- **Free slots are calculated, not stored.** A stored list could disagree with the timetable. A department's timetable is small enough to work it out each time.
- **Rooms are filtered before you choose.** Showing only valid rooms prevents a clash, where an error message would only report it.

## Limits

- The job runs every day and replaces the whole week, so it also removes one-off events added earlier.
- A room with no events on a day is missing from the free-room list, although it is free all day.
- There are no accounts: anyone who can open the app can edit the timetable.

## Run it locally

```sh
npm install
npx convex dev
```

Convex asks you to create a project and writes its address to `.env.local`. In a second terminal:

```sh
npm run dev
```

Open http://localhost:3000, then add classrooms and faculty first, because classes need both.

The refresh job in [`src/app/api/cron/route.ts`](src/app/api/cron/route.ts) has a fixed Convex address. Change it to yours before you deploy.

## Where to look

- [`convex/week.ts`](convex/week.ts): the weekly refresh and the free-slot search
- [`convex/classroom.ts`](convex/classroom.ts): the check for available rooms
