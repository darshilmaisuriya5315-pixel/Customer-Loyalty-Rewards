# Assumptions and design decisions

The brief leaves implementation and operating rules open. The choices below keep the prototype usable while making production decisions explicit.

## Business assumptions

- **One code per sealed box; QR plus printed text.** A unique hidden code gives customers a low-friction proof-of-possession flow and a manual fallback if a camera is unavailable. It is an assumption that possession is sufficient proof of purchase; no receipt or retailer verification is required in this prototype.
- **Eligible products map to fixed points.** The product/SKU-to-points mapping keeps earning rules easy to explain at the pack and straightforward to administer. Demo codes are a small allow-list; arbitrary strings must not earn points.
- **One code credits one account once.** Single-use redemption is the simplest loyalty rule to communicate and limits casual reuse. Codes are not transferable after redemption. Real registration and customer identity are outside the frontend demo.
- **Whole-number, non-cash points.** This avoids fractional accounting and keeps the UI familiar. The demo does not model expiration, returns, partial refunds, or point reversals because the client has not specified those policies.
- **Rewards have a point cost, stock, and active/inactive state.** This gives the owner the minimum fields needed to manage the catalogue. Inactive/understocked rewards should not be claimable. Admin create and status controls are demonstrated; customer reward claim processing and stock decrement are not implemented.
- **One factory admin role.** The brief describes one owner, so the prototype has a single admin experience rather than multi-tenant or granular permissions. All names, activity, customer counts, product inventory, and alerts shown are seeded examples, not real data.
- **English UI, INR example, online modern browser.** English is used because no supported language was specified; INR is retained in the example voucher. Mobile and desktop web avoid a native app dependency. Internet access is assumed for a future server-backed deployment.

## Security and fraud assumptions

- A QR code is a carrier for a secret, unguessable code, not a security control by itself. Customers should keep the code private until they redeem it.
- The demo recognizes only its pre-issued sample codes, normalizes entered codes to uppercase, and rejects unknown and previously redeemed codes. Browser local storage demonstrates repeat rejection across reloads on the same browser without introducing a backend dependency.
- Browser code and local storage are controlled by the user. Therefore this prototype's checks are illustrative only and **must not** be used to award real points or protect production rewards.
- A production deployment requires an authenticated backend and database as the source of truth. Generate high-entropy random codes with a cryptographically secure generator; store only a keyed hash of each code; bind each code to its product, point value, and issuance batch; and redeem it in a single atomic database transaction that conditionally changes `unused` to `redeemed` and credits the customer's ledger exactly once.
- Production endpoints must authenticate customers and admins, enforce authorization and input validation, use TLS, rate-limit guesses, return generic invalid-code responses, record immutable redemption/audit events, and alert on repeated failures or unusual redemption patterns. A unique database constraint/idempotency key and transaction must prevent concurrent duplicate redemptions.
- The prototype's camera panel is a visual placeholder; customers can demonstrate proof using manual code entry. Production camera scanning must decode the same signed/unguessable box code and submit it to the backend for authoritative verification.
- Authentication, registration, account recovery, admin role provisioning, physical QR-code printing, manufacturing issuance, inventory reconciliation, and privacy/retention policy are outside this frontend-only deliverable. These require client decisions and implementation before launch; they are excluded rather than simulated to avoid implying production readiness.

## Operational assumptions and limitations

- The dashboard is intended to give the owner a single place to review customer totals, points, product/code activity, reward availability, redemptions, and suspicious reuse attempts.
- Seeded dashboard activity is illustrative. The prototype does not have a server, shared data store, real-time event stream, or audit log; changes remain local to the current browser session except the demo used-code status.
- Product and customer list controls are presentation-only. Production should provide server-side search, pagination, role-protected create/update operations, code-batch export/printing, and reconciled redemption reports.
- Before launch, the owner must set code format/entropy and print placement, eligible SKUs and points, reward terms/stock policy, code and point expiry rules, refund handling, account limits, supported languages/currencies, and fraud-review procedures.
