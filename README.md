# GamingHub

A full-stack gaming platform built with **Express, TypeScript, EJS and MongoDB**. Users can register and log in, browse and compare games, view game details, join a community, maintain a profile, and play a guessing game.

<!-- Screenshots: add home, games list, game detail and profile screenshots in docs/screenshots/ and link them here. -->

## Features

- Authentication: register, login, logout, password reset by email
- Secure routes with session-based auth (`express-session` + MongoDB session store, bcrypt password hashing)
- Games catalogue and game-info pages, with fallback seed data when the database is empty
- Compare games and a guess-the-game feature
- Community pages and public/private profiles
- Theme middleware, central error handling, and a background cache worker
- Automated tests with Jest and Supertest

## Tech stack

- TypeScript · Express 5 · EJS templates
- MongoDB (native driver, `connect-mongo` sessions)
- bcrypt · dotenv · Resend (email)
- Jest · ts-jest · Supertest
- Docker · devcontainer support

## Getting started

### Prerequisites

- Node.js (LTS recommended)
- MongoDB (local instance or a MongoDB Atlas connection string)

### Run locally

```bash
npm install
cp .env.example .env   # then fill in your own values
npm run dev
```

The server starts on `http://localhost:3000` by default (`PORT` can override it).

Production build:

```bash
npm run build
npm start
```

### Environment variables

| Variable | Purpose |
| --- | --- |
| `PORT` | Port to listen on (default `3000`) |
| `MONGODB` | MongoDB connection string |
| `SESSION_SECRET` | Secret for signing session cookies (required — the app throws if it is missing) |
| `RAWG_API_KEY` | API key for the RAWG games database, used on game-info pages |
| `RESEND_API_KEY` | API key for password-reset emails |

Never commit a real `.env` file.

### Tests

```bash
npm test
```

## Project structure

```text
routers/      Route modules (games, community, compare, guess, profile, auth, …)
middleware/   Theme and secure-route middleware
views/        EJS templates
public/       Static assets
cache/        Cache worker
database.ts   MongoDB connection and seeding
session.ts    Session configuration
index.ts      App entry point
index.test.ts Test entry
```

## Roadmap

- [ ] Screenshot gallery and live demo link
- [ ] Expanded route test coverage
- [ ] CI workflow running Jest on every pull request
