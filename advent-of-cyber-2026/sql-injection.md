# SQL Injection (SQLi)

**Source:** TryHackMe Advent of Cyber 2026 (`https://tryhackme.com/adventofcyber26`)

## Goal
Understand how untrusted input in SQL queries causes SQL Injection and how to prevent it.

## Key Takeaways
- **Root cause:** Concatenating user input directly into SQL queries lets attackers alter the query structure (e.g., login bypass, unauthorized data reads).
- **Impact:** Exposure of sensitive records, authentication bypass, or unintended data modification depending on database permissions.
- **Hardening:** Use parameterized queries (prepared statements), validate inputs, and apply least-privilege database accounts.

## What I Learned
- How SQL Injection happens when application logic trusts raw input inside a query.
- Why parameterized queries separate SQL structure from user data.
