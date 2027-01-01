# Neighbourhood Watch (SOC & Log Analysis)

**Source:** TryHackMe Advent of Cyber 2026 (`https://tryhackme.com/adventofcyber26`)

## Goal
Distinguish events, logs, and alerts, evaluate timeline context against approved destinations and maintenance windows, and perform measured SOC triage in Wareville Watch.

## Key Takeaways
- **Event vs. Log:** A single occurrence (such as the 08:05 generator controller access before rule matching) is an **event**; a stored record of one or more events is a **log**.
- **Context first:** Routine traffic (`updates.wareville.local` at 08:11), planned maintenance (`Generator check at 08:05`), and test account sign-ins (`TBFC-LAPTOP-07` at 08:12) provide lead context without proving malicious intent on their own.
- **Triage sequence:** Pinning repeated connections to an unapproved destination (`10.10.24.19` at 08:13) followed immediately by controller heartbeat loss points to escalation rather than premature closure or confirmed-attack labeling.
- **Decision:** **Escalate for investigation** when anomalous activity is clear but attribution and intent remain unverified.

## What I Learned
- How to separate normal/scheduled activity from high-signal sequences on a SOC timeline.
- Why measured escalation fits partial evidence in incident triage.
