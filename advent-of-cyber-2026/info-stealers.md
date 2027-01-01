# Info Stealers 

**Source:** TryHackMe Advent of Cyber 2026 (`https://tryhackme.com/adventofcyber26`)

## Goal
Observe how info stealers extract locally stored browser credentials and validate why a password manager vault resists the same tool.

## Key Takeaways
- **Browser storage risk:** Locally saved browser passwords remain vulnerable when the decryption key is accessible on the same computer.
- **Vault defense:** Pointing the stand-in stealer at a password manager vault without the master password returned nothing.
- **Layered protection:** Combine a password manager (and clear browser-saved passwords), MFA/two-step verification (noting session theft limits), and safe software downloads.

## Lab Flow & Results
- **Browser target:** Navigated to the recovered tool directory, confirmed the tool, and ran it against browser-saved credentials — harvested the stored credentials and flag.
- **Vault target:** Ran the same stealer against the password manager vault — retrieved no credentials without the master password.

## What I Learned
- Why "encrypted at rest" in a browser is weaker than a master-password-protected vault.
- Why defense-in-depth matters when stealers also target active sessions.
