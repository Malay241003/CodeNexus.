# CodeNexus — Codeforces Ranklist & Blog

A web app for a coding community. It keeps a live **leaderboard** of members based on
their Codeforces ratings, and it has a built-in **blog** where members can write,
publish, and comment on articles.

People sign in with their Google account, link their Codeforces handle, and the app
automatically pulls their rating from Codeforces (it refreshes every 10 minutes).
Admins can manage members and announcements.

## What's inside

- **client/** — the website you see in the browser (built with React).
- **server/** — the backend that handles logins, the database, and talking to the
  Codeforces API (built with Node.js + Express + MongoDB).

## What you need before starting

- **Node.js 18** installed.
- A **MongoDB** database — either a free [MongoDB Atlas](https://www.mongodb.com/atlas)
  cluster or MongoDB running on your own computer.
- **Google OAuth credentials** (a Client ID and Client Secret) from the
  [Google Cloud Console](https://console.cloud.google.com/) so people can log in.

## How to start it

The project has two parts. Open **two terminals** — one for the server, one for the
client — and start each.

### 1. Start the server

```bash
cd server
npm install
```

Create your settings file by copying the example and filling in your own values:

```bash
copy .env.example .env      # on Windows
# cp .env.example .env      # on Mac/Linux
```

Open the new `.env` file and fill in your MongoDB link, Google credentials, etc.
Then run:

```bash
npm start
```

The server now runs at **http://localhost:3000**.

### 2. Start the client

In the second terminal:

```bash
cd client
npm install
copy .env.example .env      # on Windows
npm start
```

The website opens at **http://localhost:4000**.

That's it — open http://localhost:4000 in your browser and log in with Google.

## Notes

- The real `.env` files hold private keys and are **not** shared on GitHub. Always
  copy from `.env.example` and add your own values.
- The leaderboard updates itself every 10 minutes by fetching ratings from Codeforces.
