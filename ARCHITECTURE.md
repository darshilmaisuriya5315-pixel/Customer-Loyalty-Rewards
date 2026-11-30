# Architecture

## Stack choice

- **React 19** separates the customer and owner experiences into small UI components while keeping the demo interactions easy to follow.
- **Vite 8** provides a small, fast development/build setup for the existing React project.
- **Lucide React** supplies consistent interface icons.
- **CSS** is used directly for the responsive layout; the project does not need a component framework for this prototype.
- **Oxlint** provides a lightweight lint command already configured in the project.

The current deliverable is intentionally a frontend prototype. It has no API, database, authentication provider, QR decoder, or server-side security. Product/customer/dashboard data are seeded in `src/App.jsx`; reward creation and status changes live in React state; demo used-code status is stored in local storage.

## Prototype component map

```mermaid
flowchart LR
  Browser[Browser]
  App[React App / role switch]
  Admin[Admin views]
  Customer[Customer views]
  Seed[Seeded catalogue and sample activity]
  Local[Browser local storage\nused demo code status]
  Browser --> App
  App --> Admin
  App --> Customer
  Admin --> Seed
  Customer --> Seed
  Customer --> Local
```

The role switch is a demonstration convenience, not access control. In a real deployment, the server must derive the role from an authenticated session and enforce it on every protected API request.

## Production redemption design

For production, keep the same customer/admin separation but move all authoritative state changes behind an API. A QR code should contain a high-entropy random token; it should not encode a customer identity or trustable point amount.

```mermaid
flowchart LR
  Box[Sealed product box\nunique QR + text token] --> Customer[Authenticated customer]
  Customer --> API[Redemption API]
  API --> Auth[Verify session and ownership policy]
  Auth --> DB[(Relational database)]
  DB --> Claim[Atomic conditional claim\nunused to redeemed]
  Claim --> Ledger[Append points ledger entry]
  Claim --> Audit[Append audit event]
  Audit --> Admin[Admin monitoring dashboard]
  Ledger --> CustomerView[Updated customer balance/history]
```

The API must redeem the code and credit points in one database transaction. A unique constraint on a code's redemption and an idempotency key protect against concurrent requests and retries. Unknown, expired, inactive-product, or previously redeemed codes must not grant points. Failed attempts should be rate-limited and recorded for review without revealing whether a guessed token is close to valid.

## Production data model

| Entity | Important fields | Purpose |
|---|---|---|
| `Customer` | `id`, normalized unique `email`/phone, `created_at`, `status` | Authenticated loyalty account and customer state. |
| `AdminUser` | `id`, unique login, role, `status` | Owner/operator account; permissions are enforced server-side. |
| `Product` | `id`, `sku`, `name`, `points_per_code`, `active` | Eligible products and current earning rules. |
| `ProductCode` | `id`, `product_id`, `token_hash`, `batch_id`, `state`, `redeemed_by`, `redeemed_at` | One record per printed box code; hash rather than plaintext token; state is `unused`, `redeemed`, `revoked`, or `expired`. |
| `PointsLedgerEntry` | `id`, `customer_id`, `code_id` or `reward_claim_id`, signed `points`, `created_at` | Append-only source for points balance, with unique code credit to prevent duplicate awards. |
| `Reward` | `id`, `name`, `points_cost`, `stock`, `active`, `terms` | Owner-managed rewards and their availability. |
| `RewardClaim` | `id`, `customer_id`, `reward_id`, `points_cost`, `state`, `created_at` | Transactional customer reward claim and inventory reservation. |
| `AuditEvent` | `id`, `actor_id`, `event_type`, `subject_id`, metadata, `created_at` | Immutable admin actions, redemptions, and suspicious/failed attempts. |

`ProductCode.token_hash` should use a keyed hash (with the key kept outside the database); raw tokens should only be available to the controlled manufacturing/printing process. Deactivation, refunds, and point expiry policies are unresolved client decisions and must be designed before production.

## Reward management and monitoring

The admin dashboard groups programme totals, products, customers, rewards, redemptions, and suspicious activity. In production these views must be backed by authorized, paginated API queries and derived from ledger/audit records rather than client-side counters. Reward claims must atomically check the active flag, available stock, and customer balance before recording the claim, deducting points, and reserving inventory.
