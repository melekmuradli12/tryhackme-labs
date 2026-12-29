# Exposed Web Directories & Files

**Source:** TryHackMe Advent of Cyber 2026 (`https://tryhackme.com/adventofcyber26?ref=29920c8dff8c&utm_campaign=social_share&utm_medium=social&utm_content=room&utm_source=whatsapp&share_date=2026-12-30&shareCode=29920c8dff8c`)

## Goal
Spot exposed web directories and files on a target web server.

## Key Takeaways
- **Exposed directories & files:** Misconfigured servers can leave internal paths, configuration files (e.g., `config.env`), and backups accessible via direct URLs.
- **Directory enumeration:** Checking common paths and wordlists helps uncover hidden files and admin panels that aren't linked on the main page.
- **Hardening:** Restrict access to sensitive files, remove unnecessary artifacts, and disable directory listing.

## What I Learned
- How to spot exposed web directories and publicly accessible files on a web server.
- Why leaving configuration or backup files exposed creates security risks.
