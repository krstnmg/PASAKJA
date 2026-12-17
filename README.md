# PASAKJA

**A web-based tricycle ride-hailing system for Carrascal, Cantilan, Madrid, Carmen and Lanuza, Surigao del Sur.**

Passengers book a verified local tricycle driver, see the fare before the trip, and follow the tricycle live on the map. Each ride request goes only to approved drivers franchised in the pickup town, or to drivers going back to their own town after a trip there.

Live soft launch: <https://pasakja.infinityfreeapp.com>

## Features

**Passengers**
- Sign up with a phone number and book from any phone or computer browser
- Fixed fare shown before booking, with discounts for students, senior citizens and persons with disabilities
- Live tracking of the driver, a shareable trip link for someone they trust, and an SOS button
- Rate the driver, view ride history, and receive community alerts

**Tricycle drivers**
- Sign up with a valid government ID, license number, plate, body number and franchise town
- Receive requests only after an administrator approves the ID
- Go online, accept or decline requests from their own town, and take passengers on the way back
- See completed trips and earnings for today, this week, this month and all time

**Administrators**
- Overview of drivers, passengers and rides per town, with PDF and Excel reports
- Review driver IDs, approve or reject drivers, and suspend or reactivate accounts
- Set the fares within and between towns, the discounts, each town's tricycle color and the way-back window
- Publish community alerts, respond to SOS alerts, keep the emergency numbers of each town, and handle password reset requests

## Tech stack

| Part | Technology |
|---|---|
| Web app | React 19, TypeScript, Vite, Tailwind CSS 4 |
| Maps | Leaflet with OpenStreetMap tiles, OSRM street routes, Nominatim place names |
| API | PHP 8 with PDO (JSON REST API) |
| Database | MySQL / MariaDB |
| Notifications | Web Push with VAPID keys; installable as a web app (manifest and service worker) |
| Reports | jsPDF and write-excel-file |

## Project structure

```
src/        React app: screens, components, services (API client), hooks, styles
public/     Icons, web app manifest, service worker and offline page
api/        PHP REST API: routes, dispatch, fares, ride status, push notifications
database/   schema.sql, dated migrations/, install.sql for a new server, demo-account scripts
scripts/    Tests (API, dispatch, role routes, acceptance), load test, deployment package, admin tools
docs/       API reference, dispatch algorithm, town rules, deployment guide, test plan
```

## Running it locally

You need **Node.js 20.19 or newer** and **XAMPP** (Apache, PHP 8 and MariaDB).

1. Put the project in `C:\xampp\htdocs\PASAKJA-main` (or change `PASAKJA_API_PROXY_TARGET` in step 5).
2. Install the packages: `npm install`
3. Start Apache and MySQL in XAMPP. In phpMyAdmin, import `database/schema.sql`, then every file in `database/migrations/` in date order.
4. Copy `api/config.example.php` to `api/config.local.php` and set the database password. This file holds the secrets and is never committed.
5. Copy `.env.example` to `.env.local`.
6. Run `npm run dev` and open <http://localhost:5173>. The API health check is at `http://localhost/PASAKJA-main/api/health`.

[BACKEND_SETUP.md](BACKEND_SETUP.md) has the full setup: phone notification keys, demo accounts, testing GPS on a phone, and the security measures.

## Scripts

| Command | What it does |
|---|---|
| `npm run dev` | Starts the app at port 5173, forwarding `/api` to the XAMPP API |
| `npm run dev:phone` | Same, over `https://`, so phones on the same Wi-Fi can share GPS |
| `npm run build` | Builds the app into `dist/` |
| `npm run test:routes` | Checks which screens each role can open |
| `npm run test:dispatch` | Tests the dispatch and town rules (PHP) |
| `npm run test:api` | Tests the API (PHP) |
| `node scripts/uat/uat-run.mjs` | Runs the acceptance scenarios in a browser with Playwright |
| `node scripts/perf/load-test.mjs` | Load test with simulated users (local server only) |

## Deployment

The live site runs on InfinityFree. [docs/DEPLOY_INFINITYFREE.md](docs/DEPLOY_INFINITYFREE.md) explains the steps. After `npm run build`, `php scripts/deploy/build-package.php` assembles the upload package; `database/install.sql` sets up the database on a new server.

## Documentation

- [API reference](docs/API.md)
- [Dispatch algorithm](docs/DISPATCH_ALGORITHM.md)
- [Town franchise rules](docs/TOWN_RULES.md)
- [Test plan](docs/TEST_PLAN.md)
- [Public launch hardening](docs/LAUNCH_HARDENING.md)
- [Design decisions](docs/DECISIONS.md)
- [Performance test log](docs/evaluation/performance-test-log.txt)

---

Developed as a Software Engineering II project at North Eastern Mindanao State University – Cantilan Campus.
