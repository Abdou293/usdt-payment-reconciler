# How I built it

I led this project as product owner and technical lead. I defined the problem and the requirements,
made the architecture, scope and trade-off decisions, and set the security, testing and honesty
standards the project had to meet. The code was written by an AI coding assistant (Claude Code) under
my direction. I ran the work in seven phases, approved each phase only after its results passed tests
and checks, and decided when the project was ready to publish.

Key decisions I made:

- **Security rules before any code:** a watch-only design with no private keys or signing code,
  secrets only in a git-ignored `.env`, gitleaks on every commit and push, USDT contract addresses
  verified on-chain, and no real money in any test.
- **Expanded the scope** from TRON and Arbitrum to BNB Smart Chain and Ethereum, and required all four
  networks to be visible in the public demo.
- **Added account recovery:** password change, a one-time reset code sent only to the admin's
  Telegram, and an emergency reset for the server owner.
- **Kept the repository private** until the final documentation phase, then published it.

## Verification, not trust

Nothing was accepted on the assistant's word. Problems found along the way, and how:

| Problem | How it was caught |
| --- | --- |
| An admin could "accept" an expired order that had **no payment at all** | Unit test written for the review rules |
| The live end-to-end check reported *overpaid* for a correct payment | Live read-only run on real chain data: the sample address had received several transfers in the same block; the test sample selection was fixed |
| TronGrid rate-limited requests without an API key (HTTP 429) | Live run; retries with backoff were added |
| gitleaks flagged public contract addresses as secrets | The pre-commit hook blocked the commit; an exact allowlist was added and the hook was re-tested with a realistic fake key to prove it still blocks |
| Demo payments were ignored after a restart (simulated tx hashes repeated, so they looked like duplicates) | Clicking through the dashboard in a real browser; fixed and covered by a regression test |
| The order page crashed when showing audit details | Browser check; fixed |

## What I learned

- Writing the **rules first** (security, money, honesty) shaped every later decision.
- Testing against **recorded real API responses** and a **simulated chain** makes blockchain code
  testable without spending money.
- Idempotency, an append-only audit log and a transactional outbox are what make a payment system
  trustworthy after crashes and restarts.

## Limits

This is a portfolio project: not audited and not production-hardened. See the limitations list in the
[README](../README.md#limitations-honest-list).
