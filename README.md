# StayLedger

Node.js + PostgreSQL API for a single hotel property: rooms, reservations, guest folios, and housekeeping.

## Problem

Front-desk software has to keep room inventory and guest stays consistent under concurrent booking. StayLedger models that slice for one property: overlapping stays are rejected inside a transaction, check-out dirties the room and opens a housekeeping task, and folio money is tracked in integer paise.

## Features (as implemented)

- List properties and rooms; create rooms; update room status (`vacant_clean`, `vacant_dirty`, `occupied`, `out_of_order`)
- Create guests (requires `x-api-key`)
- Create reservations with half-open stay windows `[check_in, check_out)`; overlapping non-cancelled stays on the same room return **409**
- Check-in / check-out with room status updates; check-out inserts a pending housekeeping task
- Folio lines (charges and payments) with `balance_paise`; guest/folio routes require `x-api-key`
- Housekeeping task list/create/status updates
- SQL migrations under `migrations/`, seed script for a demo property in Leh with rooms 101 and 102
- Optional AWS deploy: one CloudFormation stack (EC2 + private RDS + Elastic IP) via `infra/`

Not built: multi-property tenancy, OTA sync, payments gateway, POS, HTTPS/TLS termination, load balancer, NAT gateway.

## Architecture

```mermaid
flowchart LR
  Client["HTTP client"] --> API["Express API<br/>src/app.js"]
  API --> Pool["pg Pool<br/>src/db.js"]
  Pool --> PG[(PostgreSQL)]
  API --> Res["Reservation txn<br/>src/reservations.js"]
  Res --> PG
  Migrate["src/migrate.js"] --> PG
  Seed["src/seed.js"] --> PG
```

Request flow: `src/server.js` loads `.env`, opens a pool, and listens. Routes live in `src/app.js`. Booking overlap and room locking run in `src/reservations.js` inside a single transaction (`SELECT … FOR UPDATE` on the room row, then an overlap query). Check-in/out use the same transaction style in `app.js`.

Optional cloud shape (`infra/template.yaml`): public HTTP on EC2 port 80, private RDS Postgres reachable only from the API security group, DB password in SSM Parameter Store, Elastic IP for a stable public address. Deploy helper: `infra/deploy.ps1` (PowerShell + AWS CLI).

## Tech stack

| Layer | Choice |
|---|---|
| Runtime | Node.js ≥ 20 (ES modules) |
| HTTP | Express 4 |
| Database | PostgreSQL (local demo uses port **5433**; AWS template uses RDS Postgres 16) |
| Drivers / libs | `pg` |
| Tests | Node.js built-in test runner (`node --test`) |
| Infra (optional) | AWS CloudFormation, EC2, RDS, SSM, Elastic IP |

## Data model

From `migrations/001_init.sql`:

| Table | Role |
|---|---|
| `properties` | One hotel (`id`, `name`, `city`) |
| `rooms` | Room number/type/status; unique `(property_id, number)` |
| `guests` | `full_name`, optional `phone`/`email` |
| `reservations` | Stay dates + status (`booked`, `checked_in`, `checked_out`, `cancelled`); index on active date ranges |
| `folios` | One open/closed folio per reservation |
| `folio_lines` | `charge` or `payment` with positive `amount_paise` |
| `housekeeping_tasks` | Per-room tasks (`pending`, `in_progress`, `done`) |

Stay semantics: a reservation occupies `[check_in, check_out)`. The checkout morning may be sold to the next guest. Money is integer paise to avoid float drift.

## API overview

Guest and folio routes require header `x-api-key` (local example value in `.env.example`). Booking is intentionally open so overlap can be exercised without the key.

| Method | Path | Notes |
|---|---|---|
| GET | `/health` | `{ ok, db }` — `503` if DB is down |
| GET | `/properties` | Demo property list |
| GET | `/rooms` | Rooms with status |
| POST | `/rooms` | `{ property_id, number, room_type }` |
| PATCH | `/rooms/:id/status` | Allowed statuses listed above |
| POST | `/guests` | `{ full_name, phone?, email? }` — API key |
| POST | `/reservations` | `201`, or `409` `room_unavailable` / `room_out_of_order` |
| POST | `/reservations/:id/check-in` | Room → `occupied` |
| POST | `/reservations/:id/check-out` | Room → `vacant_dirty`, housekeeping task opened |
| GET | `/reservations/:id/folio` | Lines + `balance_paise` — API key |
| POST | `/reservations/:id/folio/charges` | `{ description, amount_paise }` — API key |
| POST | `/reservations/:id/folio/payments` | `{ description, amount_paise }` — API key |
| GET | `/housekeeping?status=` | Optional status filter |
| POST | `/housekeeping` | `{ room_id, note? }` |
| PATCH | `/housekeeping/:id` | Task status update |

Overlap check (inside the booking transaction):

```sql
SELECT id FROM reservations
WHERE room_id = $1
  AND status <> 'cancelled'
  AND check_in < $3::date
  AND $2::date < check_out
```

`$2` is the new check-in, `$3` the new check-out. A hit returns **409** with `conflicting_reservation_id`.

## Local setup

### Prerequisites

- Node.js 20+
- PostgreSQL listening where `DATABASE_URL` points (this repo’s examples use **5433** so a default install on 5432 can stay untouched)

### Environment

```bash
cp .env.example .env
```

| Variable | Purpose |
|---|---|
| `DATABASE_URL` | Postgres connection string for migrate/seed/start |
| `API_KEY` | Shared secret for guest/folio routes |
| `PORT` | HTTP listen port (default `3000`) |

### Database

Create a role and databases that match `.env.example` and the test URL in `test/api.test.js`, for example:

```bash
# Adjust for your install. Prefer a local data dir under the repo (gitignored as .pgdata/).
initdb -D .pgdata -U stayledger --auth=trust
postgres -D .pgdata -p 5433 -h 127.0.0.1
createdb -h 127.0.0.1 -p 5433 -U stayledger stayledger
createdb -h 127.0.0.1 -p 5433 -U stayledger stayledger_test
```

On Windows PowerShell the same idea applies with your install’s `initdb`/`postgres`/`createdb` on `PATH`, still using the relative `.pgdata` directory and port `5433` — do not hard-code a user home path in scripts or docs.

### Install, migrate, run, test

```bash
npm install
npm run migrate
npm run seed
npm start
npm test
```

`GET /health` should return `{ "ok": true, "db": "up" }` when Postgres answers. Tests expect `postgres://stayledger@127.0.0.1:5433/stayledger_test`.

### Quick curl smoke

```bash
curl http://127.0.0.1:3000/health
curl http://127.0.0.1:3000/rooms
curl -X POST http://127.0.0.1:3000/guests \
  -H "content-type: application/json" \
  -H "x-api-key: dev-demo-key" \
  -d '{"full_name":"Asha"}'
```

## Project structure

```
├── docs/
│   ├── ARCHITECTURE.md
│   └── adr/
│       └── 0001-transactional-overlap-locking.md
├── infra/                 # CloudFormation + deploy.ps1
├── migrations/            # Ordered SQL migrations
├── src/
│   ├── app.js             # HTTP routes and folio/check-in/out logic
│   ├── db.js              # pg Pool + DATE parser
│   ├── env.js             # Minimal .env loader
│   ├── migrate.js         # schema_migrations runner
│   ├── reservations.js    # Stay parsing + booking transaction
│   ├── seed.js            # Demo property/rooms
│   └── server.js          # Process entrypoint
├── test/api.test.js
├── .env.example
├── package.json
└── README.md
```

## AWS (optional)

Region `ap-south-1`, stack name `stayledger`, template `infra/template.yaml`.

- EC2 `t3.micro` (Amazon Linux 2023, Node 20, systemd unit `stayledger`)
- RDS PostgreSQL 16 `db.t4g.micro`, not publicly accessible
- Port 5432 only from the API security group; SSH only from the deployer IP; HTTP 80 public
- DB password: SSM SecureString `/stayledger/db-password` (written by `infra/deploy.ps1`; not committed — see `.gitignore` for `infra/.db-password`)
- Demo API key parameter default: `stayledger-demo-key`

Requires an EC2 key pair named `stayledger` in that region, then:

```powershell
powershell -File infra/deploy.ps1
```

User-data clones `https://github.com/mav1730/stayledger.git` once on first boot. After code changes: SSH, `git pull`, `npm ci --omit=dev`, `node src/migrate.js`, `systemctl restart stayledger`.

Further design notes: [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) and [docs/adr/0001-transactional-overlap-locking.md](docs/adr/0001-transactional-overlap-locking.md).
