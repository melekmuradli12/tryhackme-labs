# Race Conditions

**Source:** TryHackMe Advent of Cyber 2026 (`https://tryhackme.com/adventofcyber26`)

## Goal
Understand how concurrent requests exploit timing windows in backend state updates and why single-use rules (such as issuing investigation tokens) can be bypassed.

## Key Takeaways
- **Root cause:** Timing and concurrency issues when multiple requests reach a state-changing endpoint before backend checks/updates complete (TOCTOU).
- **Example in lab:** Issuing investigation tokens via `POST` requests where missing locking or atomic checks can allow more than one token for a single report.
- **Classifier vs. logic:** An AI classifier is not the root cause of a race condition; the flaw sits in backend synchronization and state management.
- **Hardening:** Enforce atomic transactions, database/distributed locks, unique constraints, and idempotency keys.

## What I Learned
- How timing windows enable race conditions on `POST` operations.
- Why token issuance and balance/quota checks require server-side synchronization.
