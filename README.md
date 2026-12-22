<p align="center">
  <img src="public/assets/taskly-logo.png" alt="Taskly logo" width="110" />
</p>

<h1 align="center">Taskly</h1>

<p align="center">Plan tasks, build habits and see your progress in one workspace.</p>

<p align="center">
  <img src="https://skillicons.dev/icons?i=ts,react,vite,tailwind,nodejs,express,supabase,java" alt="TypeScript, React, Vite, Tailwind CSS, Node.js, Express, Supabase, Java" />
</p>

![Taskly dashboard with active tasks, a live clock and a calendar](docs/screenshots/dashboard.png)

## Features

- **Tasks:** priorities, categories, deadlines, search, filters and sorting
- **Recurring tasks:** completing one creates the next daily, weekly or monthly task
- **Kanban board:** to-do, high priority and completed columns
- **Habits:** daily check-ins, weekly targets, and current and best streaks
- **Analytics:** completion rate, 7-day activity, and priority and category breakdowns
- **Overdue alerts:** see what's late, then complete it or snooze it
- **Clock and alarms:** set reminders with sound
- **Accounts:** sign up, or look around as a guest

## Screenshots

| Kanban board | Habits and streaks |
| :-: | :-: |
| ![Kanban board](docs/screenshots/kanban.png) | ![Habit tracker](docs/screenshots/habits.png) |

![Analytics page](docs/screenshots/analytics.png)

*Screenshots use sample data.*

## Run it locally

You need [Node.js](https://nodejs.org) 22.12 or newer.

```bash
git clone https://github.com/VinayakV06V/Taskly.git
cd Taskly
npm install
npm run dev
```

Open http://localhost:3000 and choose **Continue as Guest**, or create an account.

### Settings (optional)

Copy `.env.example` to `.env` and fill in what you need. Never commit `.env`.

| Variable | What it does |
| :-- | :-- |
| `PORT` | Server port. The default is `3000`. |
| `ADMIN_EMAIL`, `ADMIN_PASSWORD` | Creates the admin account for the admin API. The password needs at least 12 characters. |
| `SUPABASE_URL`, `SUPABASE_ANON_KEY` | Your Supabase project, used by the server. |
| `VITE_SUPABASE_URL`, `VITE_SUPABASE_ANON_KEY` | The same project, used by the browser. |

> **Note:** sign-ups and logins are also sent to Supabase Auth. If you don't set your own project, they go to this repo's default one, so set all four Supabase variables or use guest mode.

## How it works

```text
React app  ──►  Express API  ──►  data/store.json   (users, tasks, habits)
     └──────────────┴──────────►  Supabase Auth     (sign-ups and logins)
```

- Each user only sees their own tasks and habits.
- Passwords in the local store are hashed with scrypt and a random salt.
- Every `/api/admin` route needs a signed-in admin.
- `data/` is created on first run and ignored by Git.

## Project structure

```text
server.ts        Express API, authentication and storage
src/             React app
  components/    Dashboard, Kanban, habits, analytics and dialogs
  lib/           Supabase client
java-app/        Java version of the core logic
public/          Logo and images
```

## Java version

[`java-app`](java-app) is a separate console program that rebuilds the core task and habit logic with Java collections, comparators and `java.time`. It needs JDK 11 or newer.

```bash
cd java-app
javac *.java
java Main
```

## Author

**Vinayak Varshney**: [GitHub](https://github.com/VinayakV06V) · [LinkedIn](https://www.linkedin.com/in/vinayak-varshney-69b75b378/)
