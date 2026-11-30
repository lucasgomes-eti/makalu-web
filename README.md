<h1 align="center">Makalu · Web</h1>

<p align="center">
  <b>The back office of a food delivery platform, where store owners run their stores, build their menus and work incoming orders live.</b>
</p>

<p align="center">
  <img alt="Next.js" src="https://img.shields.io/badge/Next.js-16-000000?logo=nextdotjs&logoColor=white">
  <img alt="React" src="https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black">
  <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-strict-3178C6?logo=typescript&logoColor=white">
  <img alt="MUI" src="https://img.shields.io/badge/MUI-7-007FFF?logo=mui&logoColor=white">
  <img alt="Vitest" src="https://img.shields.io/badge/tested%20with-Vitest-6E9F18?logo=vitest&logoColor=white">
</p>

---

## Overview

Makalu is a food delivery platform made of three projects that I designed and built end to end.
This repository is the **back office**: the web app store owners use to set up their stores and
menus, and to move orders from "just placed" to "delivered".

| Project                                                            | Role                             | Stack                                                |
|--------------------------------------------------------------------|----------------------------------|------------------------------------------------------|
| [makalu-android](https://github.com/lucasgomes-eti/makalu-android) | Customer app                     | Kotlin, Jetpack Compose, Ktor, Koin, Coroutines/Flow |
| [makalu-api](https://github.com/lucasgomes-eti/makalu-api)         | REST API, single source of truth | Kotlin, Spring Boot 4, PostgreSQL + PostGIS, Flyway  |
| **makalu-web** _(this repo)_                                       | Back office for store owners     | Next.js 16, React 19, TypeScript, MUI 7              |

```mermaid
flowchart LR
    A["📱 makalu-android<br/>customer"] -- REST + JWT --> API["⚙️ makalu-api<br/>Spring Boot"]
    W["🖥️ makalu-web<br/>store owner"] -- REST + JWT --> API
    API --> DB[("PostgreSQL<br/>+ PostGIS")]
    API -- publishes order events --> MQ["📡 MQTT broker<br/>(self-hosted Emitter)"]
    MQ -- live status --> A
    MQ -- live orders --> W
```

The store owner sets up menus here. The customer orders from the Android app. Every change to
the order's status reaches both sides in real time.

---

## Tech stack

| Area               | Technologies                                                                                    |
|--------------------|-------------------------------------------------------------------------------------------------|
| **Framework**      | Next.js 16 (App Router, standalone output), React 19                                            |
| **Language**       | TypeScript in strict mode, with no `any` allowed by lint                                        |
| **UI**             | MUI 7 and MUI X, one app-wide theme with light and dark color schemes                           |
| **Networking**     | Axios with request/response interceptors                                                        |
| **Realtime**       | MQTT over secure WebSockets (MQTT.js), loaded on demand in the browser                          |
| **Maps**           | Google Maps JavaScript API (`@react-google-maps/api`), Geocoder                                 |
| **Audio**          | Web Audio API for the new-order chime                                                           |
| **State & data**   | React context and two small in-house hooks, `useAsyncData` and `useAsyncAction`                 |
| **Testing**        | Vitest, React Testing Library, jsdom, V8 coverage with enforced thresholds                      |
| **Code quality**   | ESLint (flat config, `next/core-web-vitals` + `next/typescript`), `tsc --noEmit`                |
| **Delivery**       | Multi-stage Docker image running as a non-root user                                             |

---

## Architecture

### Layers

Dependencies point in one direction. Nothing below a line may import from above it.

```
        app/            Routing only. A page reads its params and renders a feature.
          │
        features/       One folder per business capability.
          │             components → hooks → api → model
          │
        shared/         Reusable UI and layout with no business knowledge.
          │
        lib/            Infrastructure: HTTP, auth storage, config, generic hooks, realtime.
```

The rule that keeps this honest: **`lib/` and `shared/` never import from `features/`.** A
feature may use anything below it. A sibling feature is imported explicitly and sparingly (menu
depends on stores for "which store am I in?").

### Anatomy of a feature

Every feature folder (`auth`, `stores`, `menu`, `orders`, `profile`) has the same four parts, in
dependency order:

| Folder        | Contains                                                                                       |
|---------------|------------------------------------------------------------------------------------------------|
| `model/`      | Types, constants, pure validation and mapping functions. No I/O, no React.                     |
| `api/`        | One function per API operation. Owns URLs, verbs and payload shaping.                          |
| `hooks/`      | Use cases. Compose `api` with `useAsyncData`/`useAsyncAction`, own form state, navigate.       |
| `components/` | Presentation. Render what a hook returns, with no HTTP calls and no URLs.                      |

A screen therefore reads top to bottom: the component says *what it looks like*, the hook says
*what happens*, the API module says *where it goes*.

### Data flow without a data library

```
component ──renders──▶ hook ──calls──▶ api function ──▶ httpClient ──▶ Makalu API
    ▲                    │                                  │
    └── state, errors ───┘            interceptors: attach token, refresh on 401
```

- **Reads** go through `useAsyncData`, which handles loading and error state, aborts the request
  on unmount and exposes `reload`.
- **Writes** go through `useAsyncAction`, which returns a result object
  (`{ ok: true, value } | { ok: false, error }`). The caller branches on it right away instead of
  reading React state that hasn't updated yet.
- **Failures** are normalised by `toApiError` into `{ status, message, internalCode, fieldErrors }`.
  The UI always shows the backend's own message, and field errors land on the matching inputs.

Each use case is listed in [`docs/USE_CASES.md`](docs/USE_CASES.md), with the code that implements
it and the test that covers it.

---

## Features

### 🔐 Sign-in with silent token refresh

Store owners sign in with email and password and get a JWT access/refresh pair from the API. The
Axios request interceptor reads the access token **on every request**, so a refreshed token takes
effect at once. When the API answers `401`, the response interceptor refreshes the session and
**retries the original request**. Concurrent `401`s share a single in-flight refresh, and a
retried request is marked so it can never loop. If the refresh token is rejected, the session is
cleared and the browser goes back to sign-in.

"Remember me" decides where the tokens live: `localStorage` survives a browser restart,
`sessionStorage` lasts only for the tab. A single module is allowed to touch storage.

`Axios interceptors` · `JWT` · `Web Storage`

---

### 🏪 Store management with a map-based location picker

An owner can run several stores and switch between them from the sidebar. The dashboard is
scoped to the selected store, and the choice is remembered per tab. Each store has a logo, a cover
image, categories and a location. The location matters: the API uses it to show the store only to
customers within 10 km.

The location picker is built on **Google Maps**. The owner can search an address (geocoding),
or click or drag the marker on the map (reverse geocoding), and the address fields follow.

`Google Maps JS API` · `Geocoder` · `React context` · `Multipart image upload`

---

### 🍔 Menu builder with configurable options

Menu items are where the platform becomes **server-driven**. Besides name, price, photo and
ingredients, each item can have configuration groups, and each group has a type:

- **Single choice**: pick one size.
- **Multiple choice**: pick any toppings.
- **Quantity**: add 2× extra cheese.

Every option has its own extra price. The Android app reads this schema from the API and renders
the matching controls at runtime, so a store can change what customers can choose without a
new app release.

Groups and options are added, edited and removed inline. Each row carries a stable client-side
key, so deleting one row never corrupts its neighbours. Validation is a pure function that returns
errors, and the server's field errors are mapped back onto the form.

`Dynamic forms` · `Pure validation` · `Server-driven UI`

---

### 📋 Live orders board

Orders arrive on a **board with one column per status**: pending, accepted, in route, finished
and cancelled. Each card shows the order number, items with their chosen options, delivery
address and total.

- **Drag and drop**, built on the native HTML5 drag-and-drop API, moves an order to its next
  status. The status rules (`PENDING → ACCEPTED → IN_ROUTE → FINISHED`, with cancellation along
  the way) live in a pure function, so the board only accepts the moves the API accepts.
  Cancelling asks for confirmation.
- **Optimistic updates.** The card moves at once and is then replaced by the order the API
  returns. If the API refuses the move, the card goes back and the reason is shown. A `400` or
  `404` means the board is out of date, so it reloads.
- **Real-time over MQTT.** The board subscribes to the store's channel on a self-hosted
  [Emitter](https://github.com/emitter-io/emitter) broker, with a read-only key issued by the API.
  A new order appears the moment the customer places it, highlighted until someone looks at it.
  Status changes made in another tab, or by another person, show up live.
- **REST stays the source of truth.** MQTT messages are treated as hints. The board refetches each
  time the connection is established and whenever an event can't be applied. Events that are not
  newer than what is on screen are dropped, which is also why a tab ignores the echo of its own
  move.
- **One connection per store and tab.** Components share a single MQTT connection, and the MQTT
  library is imported on demand, so it never runs during server rendering. Channel keys are
  renewed before they expire.
- **New-order chime.** A two-note sound is synthesised with the **Web Audio API**, so no audio
  file is shipped. It stays off until the owner turns it on, because browsers block audio until
  the user interacts with the page, and that click is the interaction. The choice is remembered.
- **Connection status.** An indicator shows whether the board is live. If the realtime service is
  down, the board says so and keeps working through manual refresh.

`MQTT.js over WSS` · `HTML5 drag and drop` · `Optimistic UI` · `Web Audio API`

---

### 🌗 Light and dark themes

A single MUI theme covers MUI core and MUI X, with light and dark color schemes based on CSS
variables. The user can follow the system setting or choose a mode. `InitColorSchemeScript`
applies the stored preference **before the first paint**, so a dark-mode user never sees a white
flash while the page loads.

`MUI CSS variables` · `Color schemes` · `No flash on load`

---

## Quality & delivery

- **237 tests across 33 test files**, written with Vitest and React Testing Library. Tests go
  through the public surface: pure functions directly, API modules with HTTP mocked, and
  components queried by role and accessible name, the way a user finds things.
- **Coverage thresholds** (78% statements and lines, 72% branches) are enforced by the test run
  itself.
- **Strict TypeScript and ESLint.** `any` is not allowed, and lint, type check and tests must all
  pass before a change is done.
- **Accessibility.** Every interactive element has an accessible name. This is checked by the
  tests, since they find elements by role and name.
- **Docker.** A multi-stage build ships only Next's standalone output, running as a non-root user
  under `dumb-init`.

Setup, environment variables and the security model are described in
[`docs/DEVELOPMENT.md`](docs/DEVELOPMENT.md).

---

## License

See [LICENSE.md](LICENSE.md).
