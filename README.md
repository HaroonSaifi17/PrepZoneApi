# PrepZone API

![Express](https://img.shields.io/badge/Express-16324f?style=flat) ![TypeScript](https://img.shields.io/badge/TypeScript-126e65?style=flat) ![MongoDB](https://img.shields.io/badge/MongoDB-455a79?style=flat)

The backend for [PrepZone](https://github.com/HaroonSaifi17/PrepZone), covering accounts, question banks, practice tests and student results.

## Getting started

Copy `.env.example` to `.env`. Supply your MongoDB URI, Google OAuth settings, admin credentials and distinct JWT secrets. Set `PORT=4040` for the local Angular client. Contact form delivery also needs `BOT_API_TOKEN` and `BOT_CHAT_ID`.

```sh
bun install --frozen-lockfile
bun run build
bun run start
```

The API defaults to port 8000 when `PORT` is absent. Use `bun run dev` for watch mode.
