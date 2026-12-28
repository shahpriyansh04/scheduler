# Scheduler

A timetable for a college department. It shows where each class is, what each teacher is doing, and which rooms are free.

**[Demo](https://scheduler-liard-nine.vercel.app)**

## What it does

- **Timetables:** a weekly calendar for every classroom and every faculty member.
- **Free rooms:** lists the empty slots of each room for any day.
- **Booking:** when you add an event, only rooms of the right type that are free at that time are offered.
- **One-off events:** the regular timetable and the current week are stored separately, so an extra lecture doesn't change the permanent schedule.
- **Weekly refresh:** a scheduled job rebuilds the week from the regular timetable.

## Built with

Next.js, TypeScript, Convex, React Big Calendar and Tailwind CSS, deployed on Vercel.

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
