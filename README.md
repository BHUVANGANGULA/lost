# FINDORA AI

A working Lost & Found MVP built with React, Vite, Express, Mongoose, and MongoDB.

## Setup

```bash
npm install
npm install --prefix server
npm install --prefix client
cp .env.example .env
npm run seed
npm run dev
```

The API starts on `http://localhost:4000`; the client starts on `http://localhost:5173`.
If no MongoDB instance is reachable, the server and seed script automatically use an in-memory MongoDB.

## Scripts

- `npm run dev` — start client and server
- `npm run build` — build both applications
- `npm run seed` — reset demo data and create a wallet match
- `npm run test` — run server Vitest tests

## Demo logins

- Admin: `admin@findora.test` / `Admin@12345`
- User A: `usera@findora.test` / `User@12345`
- User B: `userb@findora.test` / `User@12345`

Set `GEMINI_API_KEY` to enable Gemini-assisted analysis. Without it, matching clearly uses deterministic rule-based scoring.
