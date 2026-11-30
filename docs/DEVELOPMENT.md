# Development

How to run, configure and ship Makalu Web. The architecture is described in the
[README](../README.md); conventions for changing the code are in [CLAUDE.md](../CLAUDE.md).

## Prerequisites

- Node.js 20.19+ (or 22+)
- npm 10+
- Access to a running Makalu API

## Install and run

```bash
npm install
cp .env.example .env.local   # then fill in the values
npm run dev                  # http://localhost:3000
```

## Environment variables

Both are `NEXT_PUBLIC_*`, meaning they are **inlined into the browser bundle** at build
time. Never put a secret in either.

| Variable | Required | Purpose |
| --- | --- | --- |
| `NEXT_PUBLIC_API_BASE_URL` | yes | Base URL of the Makalu REST API. The app throws on boot without it. |
| `NEXT_PUBLIC_GOOGLE_MAPS_API_KEY` | no | Store location picker. Without it the picker shows a message instead of a map. |

Because the Maps key ships to the browser, restrict it by **HTTP referrer** and by
**API** in the Google Cloud console. That is the only real control over it.

Since these are build-time constants, **a production image is bound to the API URL it
was built with**. Build one image per environment, or move to a runtime-config
endpoint.

## Commands

| Command | What it does |
| --- | --- |
| `npm run dev` | Development server with hot reload |
| `npm run build` | Production build (`output: "standalone"`) |
| `npm start` | Serve a production build |
| `npm run lint` | ESLint (flat config, `next/core-web-vitals` + `next/typescript`) |
| `npm run typecheck` | `tsc --noEmit` |
| `npm test` | Vitest, single run |
| `npm run test:watch` | Vitest in watch mode |
| `npm run test:coverage` | Vitest with V8 coverage and thresholds |

Before opening a PR: `npm run lint && npm run typecheck && npm test`.

## Docker

```bash
docker build -t makalu-web \
  --build-arg NEXT_PUBLIC_API_BASE_URL=https://api.example.com .
docker run -p 3000:3000 makalu-web
```

`next.config.mjs` sets `output: "standalone"`, so the image only needs the `.next/standalone`
output plus `.next/static` and `public/`.

## Security model

**This is a browser-side token client, and it is a convenience boundary, not a
security boundary.** Tokens live in `localStorage`/`sessionStorage`, so any script
executing on the page can read them; `AuthGuard` only decides what to render.

What has to protect data is the API: it must authorise every request and assume the
client is hostile. Not every endpoint does that yet. Some store, menu and order endpoints
do not check that the caller owns the store yet; that has to be fixed in the API. Accepted
mitigations:

- Short-lived access tokens with refresh rotation.
- A strict Content-Security-Policy in front of the app.
- Restricting the public Maps key by referrer.

The real fix is `httpOnly`, `SameSite=Strict` cookies set by the API, plus Next
middleware for route protection. That requires an API change and is tracked as future
work.

## Known gaps

- Analytics is a placeholder that renders template sample data.
- Auth relies on browser storage (see **Security model**).
- No i18n layer; UI strings are inline English.
- No server-side data fetching — every screen is a client component talking to the API
  from the browser.
