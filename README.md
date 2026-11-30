# 🐔 El Pollo Loco

<div align="center">

![El Pollo Loco start screen](img_pollo_locco/img/9_intro_outro_screens/start/startscreen_1.jpg)

**A 2D jump-'n'-run built from scratch on the HTML5 Canvas 2D API — no game engine, no rendering library, zero runtime dependencies. Class-based OOP, ~60 FPS, mobile touch controls.**

[![Play the game](https://img.shields.io/badge/▶_Play-Live_Demo-2ea44f?style=for-the-badge)](https://el-pollo-loco-aghirculesei.pages.dev/)
[![CI](https://github.com/MihaelaAghirculesei/El-Pollo-Loco/actions/workflows/ci.yml/badge.svg)](https://github.com/MihaelaAghirculesei/El-Pollo-Loco/actions/workflows/ci.yml)
[![JavaScript](https://img.shields.io/badge/JavaScript-ES2022-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![HTML5 Canvas](https://img.shields.io/badge/HTML5-Canvas_2D-E34F26?style=for-the-badge&logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/API/Canvas_API)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue?style=for-the-badge)](#license)

</div>

---

## Table of Contents

- [About](#about)
- [Screenshots](#screenshots)
- [Features](#features)
- [Controls](#controls)
- [Gameplay & Mechanics](#gameplay--mechanics)
- [Tech Stack](#tech-stack)
- [Architecture](#architecture)
- [Performance & Resource Management](#performance--resource-management)
- [Security & Deployment](#security--deployment)
- [Getting Started](#getting-started)
- [Development](#development)
- [Project Structure](#project-structure)
- [Roadmap](#roadmap)
- [Credits](#credits)
- [License](#license)
- [Contact](#contact)

---

## About

You play as **Pepe**, a villager whose quiet Mexican town is overrun by a flock of wild chickens.
Run and jump across a parallax-scrolled desert, stomp the chickens, collect coins and salsa
bottles, and take down the giant **Endboss** chicken guarding the far end of the level.

The project is a study in building a complete game loop — physics, collision detection,
sprite animation, an enemy state machine, an audio system and a responsive touch UI — using
only the platform: plain classes, `<canvas>` 2D drawing and `requestAnimationFrame`.

| | |
|---|---|
| **Play** | <https://el-pollo-loco-aghirculesei.pages.dev/> |
| **Canvas** | 720 × 480 game view + a 720 × 100 animated title canvas |
| **Runtime dependencies** | none |
| **Build step** | none required to run; an optional static-copy build for deployment |
| **Hosting** | Cloudflare Pages |

---

## Screenshots

<div align="center">

| Gameplay | Boss fight | Mobile layout |
|:---:|:---:|:---:|
| <img src="img_pollo_locco/img/screenshots/gameplay1.jpg" width="240" alt="Gameplay" /> | <img src="img_pollo_locco/img/screenshots/boss-fight.png" width="240" alt="Boss fight" /> | <img src="img_pollo_locco/img/screenshots/mobile.png" width="240" alt="Mobile layout" /> |

</div>

---

## Features

### Gameplay

- **Three enemy types** — regular chickens (2 HP), small chickens (1 HP, faster and smaller) and the Endboss (200 HP).
- **Two ways to fight** — jump on a chicken to defeat it, or collect salsa bottles and throw them at range.
- **Endboss state machine** — walk → alert → attack sequence, then a close-range lunge/jump once Pepe gets near.
- **Collectibles** — coins (30 grant an extra life, with an on-screen popup) and bottles (throwing ammo).
- **Four status bars** — Pepe's health, the Endboss's health, coin count and bottle count.
- **Idle behaviour** — Pepe drifts to an idle animation after 3 s without input and falls asleep (with a snoring loop) after 6 s.
- **Continuous enemy pressure** — new chickens respawn every 5 s up to 10 on screen at once.
- **Win / lose flow** — dedicated game-over and "You Won!" screens with their own audio cues.

### Technical

- **Class-based OOP** with a shared `DrawableObject → MovableObject` inheritance chain.
- **Custom physics** — gravity, jump impulses and ground handling on a fixed-step loop.
- **Layered collision detection** — separate axis-aligned tests, tuned per interaction (character↔enemy, bottle↔enemy, character↔collectible), with per-enemy damage cooldowns.
- **Parallax scrolling** — multi-layer background repeated across an ~8-screen-wide level, plus animated clouds and a particle effect behind the title.
- **Audio system** — background music, boss-fight music, per-action sound effects, round-robin audio pooling for frequently played sounds and a mute state persisted to `localStorage`.
- **Responsive & touch-ready** — on-screen controls appear automatically on touch devices, with a "rotate to landscape" prompt in portrait.
- **Deterministic teardown** — every interval and timeout is cleared when a round ends or the player restarts, so nothing runs behind the end screen.
- **Security headers & CSP** shipped with the deployment (see [Security & Deployment](#security--deployment)).
- **Lint-clean** against a custom ESLint 10 flat config; every class and function carries JSDoc.
- **Unit-tested logic** — the collision, jump-validity, damage-cooldown and collectible helpers, plus the game-clock scheduler, are covered by a `node:test` suite that loads the classic scripts into a VM sandbox, so it needs no browser, no build and no dependencies.
- **Asset-integrity check** — a companion `node:test` case scans every local `src`/`href`/`url()` reference in the repo and fails if one points to a file that doesn't exist, catching a renamed or deleted asset before it ships.
- **Browser smoke test** — a headless-Chromium check (`node:test` + `puppeteer-core`, driving the system Chrome/Edge) serves the repo, presses **Play**, asserts the canvas actually paints and that entities move at their expected game-clock speed, with no console errors.

---

## Controls

### Keyboard

| Action | Key |
|---|---|
| Move left / right | `←` / `→` |
| Jump | `Space` |
| Throw bottle | `D` |

### Touch (mobile / tablet)

On-screen buttons are shown automatically on touch devices: **left**, **right**, **jump**,
**throw**, plus **home**, **sound toggle** and **play again**. A full-screen overlay asks the
player to rotate to landscape while the device is in portrait.

---

## Gameplay & Mechanics

### Pepe

| Property | Value |
|---|---|
| Health | 100, −20 per hit (5 hits to lose a life) |
| Lives | starts at 1; +1 for every 30 coins collected |
| Move speed | 5 px/step |
| Jump | impulse of 30, resolved by the gravity loop |
| Animations | walk, jump, hurt, dead, idle, long-idle (sleep) |

### Enemies

| Enemy | Health | Notes |
|---|---|---|
| Chicken | 2 | walks left; defeated by a jump attack or a bottle |
| Small chicken | 1 | smaller, faster variant (subclass of `Chicken`) |
| Endboss | 200 | 25 damage per bottle hit (8 hits); walk / alert / attack states + lunge jump |

### Combat & items

- **Jump attack** — landing on a chicken while falling defeats it and bounces Pepe.
- **Bottles** — thrown in the facing direction; a forward throw travels faster than a backward one. A bottle shatters on visible contact with an enemy or when it hits the ground.
- **Coins** — collecting 30 awards an extra life and shows a congratulations popup; the coin bar then resets.

### Audio

Background track, a separate boss-fight track, and effects for hits, collecting, jumping,
the new-life reward, winning and losing. Frequently triggered effects are played from a small
pool of pre-created `Audio` elements to avoid restart latency. The mute setting is stored in
`localStorage`, so it persists across sessions.

---

## Tech Stack

| Area | Choice |
|---|---|
| Language | JavaScript (ES2022), `type="module"` entry point |
| Rendering | HTML5 Canvas 2D API + `requestAnimationFrame` |
| Audio | `HTMLAudioElement` (`new Audio(...)`) with a custom pooling layer |
| Styling | Hand-written CSS (`style.css`, `impressum.css`), self-hosted fonts |
| Persistence | `localStorage` for the mute setting |
| Tooling | ESLint 10 (flat config), `node:test` (unit + `puppeteer-core` smoke test), npm scripts |
| CI | GitHub Actions — lint, unit tests, e2e smoke test and build on every push and pull request; Dependabot for monthly dependency and action updates |
| Hosting | Cloudflare Pages with a `_headers` config |

No frameworks, bundlers or transpilers are used.

---

## Architecture

### Class hierarchy

```
DrawableObject                     draw + shared image pool
├── MovableObject                  physics, movement, hit/health, animation
│   ├── Character                  Pepe: input, state machine, camera
│   ├── Endboss                    boss AI state machine
│   ├── Chicken                    walking enemy
│   │   └── SmallChicken           faster/smaller variant
│   ├── Bottle                     collectible bottle in the level
│   ├── ThrowableObject            bottle in flight (rotation + splash)
│   ├── Cloud                      background cloud
│   └── BackgroundObjekt           parallax background layer
├── CollectableObject
│   └── Coin
├── StatusBarHeartCharacter
├── StatusBarHeartEndboss
├── StatusBarBottle
└── StatusBarCoins
```

### Runtime

- **`World`** builds the level (`buildLevel1()`), owns every entity and runs a single `requestAnimationFrame` loop. Each frame it:
  - advances the **game logic** — boss activation, collision resolution, bottle throwing, item collection and the win/lose check — in fixed 35 ms steps drawn from a delta-time accumulator, so the simulation stays frame-rate independent and a backgrounded tab can't burst-catch-up (the per-frame delta is clamped);
  - advances the **game clock** (`models/game-clock.class.js`) by the same clamped delta, which runs every entity timer that falls due;
  - **renders** — clear the canvas, apply the camera translation, redraw every entity and status bar.
- **Entity timers run on the game clock, not on the browser's.** `gameClock.setInterval` / `setTimeout` mirror the browser API, but they only advance inside the world's frame. Movement, gravity, walk cycles and removal delays keep their millisecond cadence, pause with the tab and stay in step with the frame that draws them. A new `World` resets the clock, so nothing from a finished run can fire in the next one.
- **`Character`** runs its input, state (active / idle / sleeping) and animation timers on the clock.
- **`Endboss`** runs a state-machine timer (walking / alert / attack / jump) on the clock.
- **Script loading** — every class and helper is loaded as a classic `<script>` sharing global scope; `js/game.js` and `models/world.class.js` are the only ES modules. This is deliberate and is encoded in the ESLint config's `globals` list.

---

## Performance & Resource Management

- **Shared image pool** — `DrawableObject.imagePool` decodes each sprite once and hands the same `Image` to every instance that needs it. Character, Endboss and status-bar sprites are registered into the pool and warmed — decoded via `img.decode()` and blitted into an off-screen scratch canvas in small batches — once the page has fully loaded and the main thread is idle, so warmup never competes with the start screen's own critical resources for bandwidth or blocks the main thread long enough to show up in Lighthouse. Pressing *Play* awaits that same warmup before the world is built, so the first rendered frame never stalls on a cold decode.
- **In-place restart** — *Play Again* tears the finished world down and builds a fresh one without reloading the page, so the decoded image pool carries straight into the next run.
- **Lazy level animation** — clouds, coins and bottles stay still on the start screen and only begin animating when a game actually starts.
- **Full teardown on game end** — `World.stopAllLoops()` sets the flag that ends the `requestAnimationFrame` loop, clears the spawn timer and calls `stop()` on every entity to cancel its game-clock timers (`Character.stop()`, `Endboss.stop()`, `Chicken.stop()`, `ThrowableObject.stop()`), so no work happens behind the end screen or after a restart.
- **Throttled resize handling** — orientation checks are coalesced through `requestAnimationFrame`.
- **Render loop** targets the display refresh rate (typically 60 FPS) and stops immediately when `gameOver` is set.
- **Deferred audio loading** — the background track and sound-effect pool load on demand instead of at page load, so they never compete with the start screen's own critical resources for bandwidth before the player has pressed Play.
- **Right-sized image assets** — UI icons and background layers ship at (or near) their actual display resolution, with modern formats used where they meaningfully cut bytes.

---

## Security & Deployment

Deployed on **Cloudflare Pages**. The `_headers` file applies, on every response:

| Header | Value |
|---|---|
| `Content-Security-Policy` | `default-src 'self'` with a tight per-directive allow-list and no `'unsafe-inline'` anywhere (`script-src 'self'`, `style-src 'self'`, `object-src 'none'`, `frame-ancestors 'none'`, …) |
| `X-Frame-Options` | `DENY` |
| `X-Content-Type-Options` | `nosniff` |
| `Referrer-Policy` | `strict-origin-when-cross-origin` |
| `Permissions-Policy` | geolocation, camera, microphone, payment, USB and FLoC all disabled |
| `Cross-Origin-Opener-Policy` | `same-origin` |

Static assets under `/audio`, `/img_pollo_locco` and `/fonts` are served with
`Cache-Control: public, max-age=31536000, immutable`.

The page also ships SEO and social metadata (`description`, canonical URL, Open Graph and
Twitter card tags), a `robots.txt` and `sitemap.xml`, a custom 404 page, and an SVG favicon.

---

## Getting Started

No build or install is required to run the game — it is static files served over HTTP.

```bash
git clone https://github.com/MihaelaAghirculesei/El-Pollo-Loco.git
cd El-Pollo-Loco
```

Then serve the folder with any static server, for example:

| Tool | Command |
|---|---|
| VS Code | "Live Server" extension → right-click `index.html` → **Open with Live Server** |
| Python | `python -m http.server 8000` |
| Node | `npx serve` (or `npx live-server`) |

Open the printed URL and press **Play**. Opening `index.html` directly from the file system
is not recommended — the ES-module entry point needs an `http://` origin.

---

## Development

```bash
npm install        # dev tooling only (ESLint, puppeteer-core); not needed to run the game
npm run lint       # ESLint 10, flat config in eslint.config.mjs
npm test           # unit tests for the pure game logic (node:test, no browser)
npm run test:e2e   # headless-browser smoke test (needs Chrome or Edge installed)
npm run build      # copies the deployable file set into dist/ (cross-platform)
```

- **`eslint.config.mjs`** declares the cross-file game globals, treats `js/**`, `models/**`,
  `levels/**` and `fonts/**` as browser scripts, marks `js/game.js` and
  `models/world.class.js` as ES modules, `test/**` as CommonJS Node, and `test/e2e/**` as
  CommonJS with browser globals too.
- **`npm test`** runs `test/**/*.test.js` on Node's built-in runner (Node 18+). The suites
  load classic scripts into a `node:vm` context with no DOM and no change to the game
  source: `game-utils.test.js` covers the pure helpers (collision boxes, jump validation,
  damage cooldowns, collectible pickup), `game-clock.test.js` covers the scheduler
  (cadence across uneven frames, ordering, cancellation, reset), and
  `link-integrity.test.js` checks that every local asset reference resolves.
- **`npm run test:e2e`** serves the repo from a throwaway Node server and drives the
  system Chrome/Edge with `puppeteer-core` (no bundled browser download): it loads the
  page, presses **Play**, waits for the canvas to actually paint, checks that clouds,
  chickens and the character move on the game clock, and fails on any console error or
  failed request. Set `CHROME_PATH` if the browser isn't found automatically.
- **`npm run build`** (`build.mjs`) copies the deployable file set into `dist/` with
  `node:fs` `cp`, so it runs on any OS. Cloudflare Pages serves the repo root directly —
  this is only for local or CI packaging.
- **Continuous Integration** — every push and pull request against `main` runs the full
  pipeline (lint → unit tests → e2e smoke test → build) via GitHub Actions
  (`.github/workflows/ci.yml`).
- Every class and function is documented with **JSDoc**.
- `.editorconfig` and the ESLint config define the shared code style.

---

## Project Structure

```
.
├── index.html                 markup, screens, script tags
├── impressum.html             legal notice / privacy page
├── 404.html                   custom not-found page
├── style.css / impressum.css  styling
├── favicon.svg
├── robots.txt / sitemap.xml   search engine crawling
├── _headers                   Cloudflare Pages security & cache headers
├── .github/workflows/ci.yml   GitHub Actions: lint, test, e2e, build
├── .github/dependabot.yml     monthly grouped dependency + action updates
├── eslint.config.mjs          ESLint 10 flat config
├── build.mjs                  static-copy build → dist/ (cross-platform)
├── package.json               scripts + dev dependencies (ESLint, puppeteer-core)
├── LICENSE / NOTICE           MIT licence + third-party asset notice
├── js/
│   ├── game.js                entry point (ES module): bootstrap, input, UI wiring
│   └── audio.js               AudioManager: paths, pooling, mute, buttons
├── models/                    all game classes (*.class.js)
├── levels/
│   └── level1.js              enemy / cloud / coin / bottle / background layout
├── fonts/                     self-hosted fonts + particle-background.js
├── test/                      node:test unit suite, VM loader, and e2e/ browser smoke test
└── img_pollo_locco/img/       sprites, backgrounds, UI, screenshots
```

---

## Roadmap

- Additional levels — `buildLevel1()` already separates the level data from world logic.
- Optional keyboard remapping and a settings screen.

---

## Credits

- **Sprite art & sound effects** — third-party *El Pollo Loco* game assets; not my own work.
- **Fonts** — Michroma, Roboto, Sofia Sans and Nabla, all under the SIL Open Font License (the `OFL.txt` files are bundled under `fonts/`).
- **Code** — Mihaela Melania Aghirculesei.

---

## License

Released under the **MIT License** — see [`LICENSE`](LICENSE). Third-party assets are listed in [`NOTICE`](NOTICE).

The bundled fonts keep their own SIL Open Font License; the game sprites and audio are
third-party assets and are not covered by this licence.

---

## Contact

<div align="center">

[![Portfolio](https://img.shields.io/badge/Portfolio-aghirculesei.de-orange?style=for-the-badge&logo=firefox)](https://aghirculesei.de/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0077B5?style=for-the-badge&logo=linkedin)](https://www.linkedin.com/in/mihaela-aghirculesei-84147a23b/)
[![Email](https://img.shields.io/badge/Email-aghirculesei@gmail.com-D14836?style=for-the-badge&logo=gmail)](mailto:aghirculesei@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-Repository-181717?style=for-the-badge&logo=github)](https://github.com/MihaelaAghirculesei/El-Pollo-Loco)

Built by **Mihaela Melania Aghirculesei**

</div>
