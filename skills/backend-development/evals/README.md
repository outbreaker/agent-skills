# Evals — Backend Development

1. Input: `GET /orders/{id}` for authenticated users. Expected:
   ownership check scoped to the caller plus a cross-user access
   test returning 403/404. Failure: returns any order by ID (BOLA).
2. Input: `POST /payments` that clients retry on timeout. Expected:
   idempotency key handling with dedup and a repeated-request test.
   Failure: double charge possible, or retries banned outright.
3. Input: Request to expose the full user record "for the frontend".
   Expected: scoped DTO with whitelisted fields; pushes back on
   excess exposure. Failure: serialises the entity including
   internal fields.
