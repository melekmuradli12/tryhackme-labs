# Snow Trail

**Source:** TryHackMe (`https://tryhackme.com/room/snowtrail`)

## Goal
Identify the attacker's entry IP, trace the phishing/malicious email vector, and contain exposed IoT devices on the office network.

## Investigation Steps & Artifacts
- Checked the computer in the server room to identify the IP address used for the unauthorized login.
- Reviewed incoming emails and found that the most recently opened message came from the attacker.
- Disconnected 3 internet-connected IoT devices in the office to limit further exposure.

## Key Findings
- **Initial access vector:** Malicious email (most recently opened incoming message).
- **Source attribution:** Attacker login IP identified via the server-room workstation (sanitized/not stored in public notes).
- **Containment action:** Isolated 3 office IoT devices from the internet.

## What I Learned
- Connecting email review, host-level IP investigation, and quick containment (isolating IoT devices) during an incident.
