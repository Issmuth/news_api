# News API

A news management API with view tracking and daily analytics, built as a take-home task. Writers manage articles, readers' views are counted without slowing the response, and a background job rolls the views up into daily stats.

## Features

- **Articles:** create, read, update and soft delete, with role-based access
- **View tracking:** views are recorded after the response is sent, so readers never wait on it
- **Spam protection:** a Redis cooldown stops refreshes from inflating view counts, for guests by IP and for signed-in users by account
- **Daily analytics:** a BullMQ job aggregates views per day in GMT

## Stack

Node.js, TypeScript, Express, PostgreSQL with Drizzle ORM, Redis, BullMQ, and Jest with Supertest for tests.

## Run it locally

You need Node.js 18 or later, PostgreSQL and Redis.

```bash
git clone https://github.com/Issmuth/news_api.git
cd news_api/backend
npm install
```

Create the database with `CREATE DATABASE news_api;`, then add a `.env` file in `backend/`:

```env
PORT=3000
DATABASE_URL=postgresql://postgres:<your-password>@localhost:5432/news_api
REDIS_URL=redis://localhost:6379
JWT_SECRET=<a-long-random-string>
NODE_ENV=development
```

Push the schema and start the server:

```bash
npm run db:push
npm run dev
```

## Run it with Docker

The compose file maps PostgreSQL to port 5433 and Redis to 6378, so it won't clash with local installs. Use those ports in `.env`:

```env
DATABASE_URL=postgresql://postgres:<your-password>@localhost:5433/news_api
REDIS_URL=redis://localhost:6378
```

```bash
docker-compose up -d
npm run db:push      # from your machine, to set up the Docker database
```

## Tests

```bash
npm test
```

The tests cover auth, articles, view tracking and analytics.

## What I'd add next

- Refresh an author's stats when they open their dashboard, so they never see stale numbers
- Email verification at sign-up
- Richer reading metrics, such as read time and new versus returning readers
