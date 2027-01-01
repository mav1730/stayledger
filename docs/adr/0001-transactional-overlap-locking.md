# ADR 0001: Transactional room lock + SQL overlap for bookings

## Status

Accepted (implemented in `src/reservations.js`).

## Context

Two concurrent `POST /reservations` requests for the same room and overlapping dates must not both succeed. A check-only query outside a transaction can race. Application-level locks would still need a shared store. Stay windows are half-open (`[check_in, check_out)`), so adjacent stays that meet on the checkout morning are allowed.

## Decision

Create reservations inside a single Postgres transaction that:

1. `SELECT … FROM rooms WHERE id = $1 FOR UPDATE` (serialize bookers for that room; also detect missing / `out_of_order` rooms)
2. Run an overlap query against non-cancelled reservations for that room
3. Insert the reservation and an open folio, then `COMMIT`

On overlap, return HTTP **409** with `room_unavailable` and `conflicting_reservation_id`.

## Consequences

- Correctness depends on Postgres row locking, not on a single Node process — safe across multiple API instances sharing one database.
- Contended rooms queue on the room row lock; throughput for a single popular room is limited by that serialization (acceptable for a single-property desk API).
- Cancelled stays are excluded from the overlap predicate, so they free inventory without deleting history.
- There is still no DB exclusion constraint encoding the date range; the transaction is the guard. A future hardening could add an exclusion constraint with `daterange` / `gist` if defense in depth is required.
