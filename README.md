# FlashReserve

Ten buyers try to reserve the last item in a flash sale. One should get a hold, nine should see a conflict, and stock should end at zero. FlashReserve implements that rule in PostgreSQL and checks it with concurrent requests against an Express API.

[Run locally](#run-locally) · [Try the API](#api) · [Reservation service](src/reservations/service.ts) · [Integration tests](tests/integration/reservation.test.ts)

![FlashReserve storefront in Indonesian with a 15-minute hold indicator and a limited-stock product catalog](https://github.com/user-attachments/assets/1388b192-99b5-41cd-990c-d347fe74600e)

## Architecture

The browser and JSON API share a Node.js service. Express serves the [storefront](public/) and routes requests to the [reservation service](src/reservations/service.ts). Drizzle ORM manages transactions against PostgreSQL, which holds the inventory and reservation records.

```mermaid
flowchart LR
    Browser[Browser] --> API[Express API]
    API --> Service[Reservation service]
    Timer[Expiry timer] --> Service
    Service --> DB[(PostgreSQL)]
    Service --> Invoice[Simulated invoice]
```

| Layer | Implementation |
| --- | --- |
| HTTP and UI | [Express 5 routes](src/app.ts), TypeScript, HTML, CSS and browser JavaScript |
| Storage | [Drizzle schema](src/db/schema.ts), node-postgres and [SQL migrations](migrations/) |
| Background work | [Startup and interval timer](src/server.ts) in the application process |
| Verification | Vitest, Supertest, ESLint, TypeScript and [GitHub Actions](.github/workflows/ci.yml) |

## How stock stays consistent

### Reserve

A separate read and write would let two buyers act on the same stock count. The service tests availability as part of the write. This is the parameterized SQL equivalent of the update in the service.

```sql
UPDATE products
SET stock = stock - $1
WHERE id = $2 AND stock >= $1
RETURNING id;
```

If no row is returned, the API responds with `409 Conflict`. Otherwise it inserts a pending reservation and issues a simulated invoice within the transaction. An invoice error rolls back the reservation and the stock change. A database constraint also prevents negative stock.

### Check out or release

Each hold lasts **15 minutes**. Checkout locks the reservation row with `FOR UPDATE`. Only a pending hold can change state.

| Event | Final status | Inventory |
| --- | --- | --- |
| Payment succeeds before expiry | `paid` | The reserved units stay sold. |
| Payment fails while pending | `failed` | The transaction returns the units. |
| The timer releases an overdue hold, or a late payment arrives | `expired` | The transaction returns the units. |
| Checkout is repeated after a final status | Unchanged | No stock movement. The response includes `"changed": false`. |

The server checks for overdue holds at startup and every **15 seconds**. The sweep updates only pending rows, then restores stock for the returned rows in the same transaction. A [partial index](migrations/0002_product_details_and_reservation_status.sql) covers pending expiry times.

## Run locally

Use Node.js 22, npm and an empty PostgreSQL database dedicated to this demo. The CI configuration uses PostgreSQL 16. The checkout endpoint has no authentication and the demo never contacts a real payment provider. Keep it on a trusted local network.

From the repository root on the branch containing the application, install dependencies and create a local configuration if one does not exist.

```sh
npm ci
node -e "const fs = require('node:fs'); if (!fs.existsSync('.env')) fs.copyFileSync('.env.example', '.env')"
```

Edit `.env` before running migrations. The [database configuration](src/db/config.ts) reads `DATABASE_URL` first. Otherwise, set `DB_CONNECTION=pgsql`, `DB_HOST`, `DB_PORT`, `DB_DATABASE`, `DB_USERNAME` and `DB_PASSWORD`. Use local credentials and keep them out of Git. The application defaults to port 3000.

```sh
npm run db:migrate
npm run db:seed
npm run dev
```

Open [localhost:3000](http://localhost:3000/). Use `npm start` to run without watch mode. The [seed script](scripts/seed.ts) inserts three demo products on a fresh database. Running it again updates titles and prices while preserving stock counts.

### Try the last-item scenario

1. Open the catalog in two browser windows. On a fresh seed, `Headphone Nirkabel` has one unit.
2. Reserve it in one window. A competing request for the same item should receive `409` while the hold is pending.
3. Simulate a failed payment. Refresh the catalog to see the unit return. Repeat the checkout request using the same holding ID to see that the stock stays at one.

## API

Use `Content-Type: application/json` for POST requests. Replace the example IDs with values from the previous response.

### List products

`GET /api/products` returns product IDs, SKUs, titles, prices in Indonesian rupiah and available stock.

### Reserve stock

```http
POST /api/reservations
Content-Type: application/json

{
  "productId": "<product UUID>",
  "quantity": 1
}
```

| Response | Meaning |
| --- | --- |
| `201 Created` | The response includes `holdingId`, `expiresAt` and `invoiceId`. |
| `400 Bad Request` | A required field is missing, the type is wrong or the quantity is not a positive integer. |
| `409 Conflict` | The conditional update could not reserve the requested units. |
| `502 Bad Gateway` | The transaction failed. The tests exercise this by injecting a failing invoice service. |

### Check out

```http
POST /api/reservations/<holdingId>/checkout
Content-Type: application/json

{ "outcome": "failed" }
```

Use `paid` to simulate a successful payment. For a failed payment on a pending hold, the first call returns `{"status":"failed","changed":true}`. A retry returns `{"status":"failed","changed":false}`. An unsupported outcome returns `400` and an unknown holding UUID returns `404`.

## Testing

Use a **separate, disposable PostgreSQL database**. Set `DATABASE_URL` for the test shell before running both migrations and tests. The suite uses the same configuration as the application and exercises the expiry sweep across pending holds.

```sh
npm run lint
npm run typecheck
npm run db:migrate
npm test -- --run
```

The [five integration tests](tests/integration/reservation.test.ts) cover the hold deadline, ten concurrent buyers for one unit, rollback on invoice failure, repeated failed checkout and repeated expiry sweeps. Use `npm test` for interactive development. The [CI workflow](.github/workflows/ci.yml) targets pull requests into `main` and provisions PostgreSQL for the checks.

## Engineering trade-offs

The conditional update makes PostgreSQL responsible for availability, while the row lock keeps checkout retries consistent. The local invoice stub makes rollback easy to demonstrate. A real payment provider would require handling external side effects independently of database rollback.

Before shared deployment, add authenticated checkout, reservation ownership checks and a strategy for reconciling payment events. A useful next test would race an expiry sweep against checkout for the same hold.

## Intended use

This is a portfolio and learning project with simulated payments.
