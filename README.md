# FlashReserve

Ten buyers try to reserve the last item in a flash sale. One should get a hold, nine should see a conflict, and stock should end at zero. FlashReserve implements that rule in PostgreSQL and checks it with concurrent requests against an Express API.

**[Browse the application](https://github.com/ariatapin/flashreserve/tree/master) · [Run locally](https://github.com/ariatapin/flashreserve/blob/master/README.md#run-locally) · [Read the integration tests](https://github.com/ariatapin/flashreserve/blob/master/tests/integration/reservation.test.ts)**

The implementation and full setup guide are on the [`master` branch](https://github.com/ariatapin/flashreserve/tree/master).

![FlashReserve storefront in Indonesian with a 15-minute hold indicator and a limited-stock product catalog](https://github.com/user-attachments/assets/1388b192-99b5-41cd-990c-d347fe74600e)

## How it works

- **Reserve the last item.** A conditional SQL update checks stock and decrements it in the same statement. The transaction also creates the hold and issues a simulated invoice.
- **Handle retries.** Checkout locks the reservation before updating its status. A repeated failure cannot return the same stock twice.
- **Release expired holds.** A hold lasts 15 minutes. A background task runs at startup and every 15 seconds to release overdue holds.

The browser demo and JSON API share one Node.js service. Payments are simulated. Use a local database with fictional data.

| Explore | What to look for |
| --- | --- |
| [Reservation service](https://github.com/ariatapin/flashreserve/blob/master/src/reservations/service.ts) | Conditional stock updates, invoice rollback and checkout locking |
| [HTTP API](https://github.com/ariatapin/flashreserve/blob/master/src/app.ts) | Product listing, reservations and checkout |
| [Database migrations](https://github.com/ariatapin/flashreserve/tree/master/migrations) | Stock constraints and the index for pending holds |
| [Test scenarios](https://github.com/ariatapin/flashreserve/blob/master/README.md#testing) | Concurrent buyers, failed payments and expiry retries |

**Stack** · TypeScript, Express, PostgreSQL, Drizzle ORM, Vitest and Supertest
