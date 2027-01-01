# Prompt Injection 

**Source:** TryHackMe Advent of Cyber 2026 (`https://tryhackme.com/room/promptinjection-aoc2026-t66h53dwa0?utm_campaign=social_share&utm_medium=social&utm_content=room&utm_source=whatsapp&share_date=2027-01-01&shareCode=29920c8dff8c`)

## Goal
Understand how prompt injection manipulates LLM instructions and how to defend against it.

## Key Takeaways
- **Prompt injection:** Untrusted user input overrides or bypasses system/developer instructions inside an LLM workflow.
- **Impact:** Unauthorized disclosure of hidden context, policy bypass, or unintended actions in connected tools.
- **Hardening:** Separate instructions from untrusted data, apply strict tool/output permissions, and treat model responses as unverified.

## What I Learned
- How crafted prompts can steer an AI assistant past intended guardrails.
- Why defense-in-depth outside the prompt is essential for LLM applications.
