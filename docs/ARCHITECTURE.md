# Architecture

StayLedger is a small Express API in front of PostgreSQL for one hotel property. There is no separate domain layer or message bus: HTTP handlers talk to SQL through a shared `pg` pool.

## Runtime components

| Component | Responsibility |
|---|---|
| `src/server.js` | Load `.env`, create pool, listen on `PORT` |
| `src/app.js` | Route table, API-key gate, folio math, check-in/out transactions |
| `src/reservations.js` | Stay date validation and booking transaction (room lock + overlap) |
| `src/db.js` | Pool factory; DATE columns returned as `YYYY-MM-DD` strings |
| `src/migrate.js` | Apply `migrations/*.sql` once each via `schema_migrations` |
| `src/seed.js` | Idempotent demo property + two rooms |
| PostgreSQL | Source of truth for inventory, stays, folios, housekeeping |

```mermaid
sequenceDiagram
  participant C as Client
  participant A as Express
  participant P as Postgres
  C->>A: POST /reservations
  A->>P: BEGIN
  A->>P: SELECT room FOR UPDATE
  A->>P: Overlap SELECT on reservations
  alt conflict
    A->>P: ROLLBACK
    A-->>C: 409 room_unavailable
  else free
    A->>P: INSERT reservation + folio
    A->>P: COMMIT
    A-->>C: 201 reservation
  end
```

## Consistency choices

- **Booking:** Lock the room row, reject `out_of_order`, then test half-open date overlap among non-cancelled reservations. See ADR 0001.
- **Stay lifecycle:** Check-in requires `booked`; check-out requires `checked_in`. Both update room status in the same transaction; check-out also inserts a housekeeping task.
- **Money:** Folio amounts are positive integers in paise. Balance is Σ charges − Σ payments in application code when reading a folio.
- **Auth surface:** Only guest create and folio read/write require `x-api-key` (timing-safe compare). Booking stays open for easy overlap demos.

## Local vs AWS

Locally the process reads `DATABASE_URL` and `API_KEY` from the environment (optionally via `.env`). The CloudFormation template creates a private RDS instance and an EC2 host whose user-data writes `/opt/stayledger/.env` from SSM and starts a systemd unit. There is no NAT gateway or load balancer in the template; HTTP is served directly on port 80.
