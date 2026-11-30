# Manual test plan and results

Environment: local Vite server at `http://127.0.0.1:5174/`, desktop browser, demo data. The manual results below were observed during implementation on 2026-11-30. These tests exercise the frontend prototype only, not a production service.

| ID | Test | Expected result | Result |
|---|---|---|---|
| M-01 | Run `npm run build`. | Vite creates a production bundle and exits successfully. | **PASS** — build completed successfully after the final documentation and page metadata changes. |
| M-02 | Run `npm run lint`. | Oxlint exits without reported issues. | **PASS** — no lint diagnostics. |
| M-03 | Load the app and inspect the admin dashboard. | Admin navigation, loyalty statistics, redemption chart, recent activity, and redemption rows render. | **PASS** — dashboard rendered in the browser. |
| M-04 | Switch to Customer, open Scan Code, enter `FTR-0000-0000`. | Show an unrecognized-code error; do not show a successful point award. | **PASS** — “Code not recognized” shown. |
| M-05 | Enter `FTR-75A2-3C1` for the first time. | Show successful verification and the linked 450-point award. | **PASS** — “Verified! 450 points added for Industrial Lubricant 5L.” shown. |
| M-06 | Submit `FTR-75A2-3C1` again, then reload and submit it again. | Reject both attempts as already redeemed; local browser status survives reload. | **PASS** — both attempts showed “This code has already been redeemed.” |
| M-07 | Enter the seeded used code `FTR-84X2-7Q9`. | Reject it as already redeemed. | **PASS** — repeated-code warning shown. |
| M-08 | In Admin > Rewards, create a reward with a name, positive point cost, and stock. | New reward appears in the catalogue. | **PASS** — “Test Reward” appeared with the submitted values. |
| M-09 | Use the camera-scanning control. | The prototype must not imply that an unimplemented scanner succeeded. | **PASS** — camera control is disabled and labeled “Camera scanning coming soon.” |

## Not covered by these tests

- Real registration/login, account recovery, authorization, server/database behavior, race-safe redemptions, code generation/printing, and actual QR camera decoding.
- Customer reward claim, balance deduction, and stock reservation; these are not implemented.
- Mobile-device/browser visual checks, assistive-technology testing, localization, and end-to-end testing against a production API.

The production security design and additional rollout decisions are documented in [ASSUMPTIONS.md](./ASSUMPTIONS.md) and [ARCHITECTURE.md](./ARCHITECTURE.md).
