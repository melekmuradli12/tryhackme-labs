# IDOR & Broken Access Control

**Source:** TryHackMe Advent of Cyber 2026 (`https://tryhackme.com/adventofcyber26`)

## Goal
Identify and demonstrate an Insecure Direct Object Reference (IDOR) vulnerability in a web portal.

## Key Takeaways
- **IDOR:** Changing a predictable identifier (such as `user_id`) in a request lets one user access another user's record when authorisation checks are missing.
- **Impact:** Lower-privilege accounts can read sensitive or privileged data, such as another subscriber's profile or private notes.
- **Hardening:** Verify object ownership on the server for every request and derive the active user from the authenticated session rather than trusting URL parameters.

## Summary of Flow
- Signed in to the subscriber portal and changed `user_id` (e.g., to `52`) to confirm access control flaws.
- Requested `account.php` with `user_id=1` (a high-value account) to view private notes and recover the flag.

## What I Learned
- How IDOR works in practice when object IDs are manipulated.
- Why missing authorisation checks on high-value records create serious data exposure risks.
