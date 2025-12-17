# User Manual

Welcome to the comprehensive manual. This is where you learn to organize your secrets so effectively that you'll forget you even have them (until you need them, of course).

## The Interface (HUD)

The PassFX interface is divided into three main zones. We call it the "Security Command Center," because "Text-based GUI" sounded too boring.

1.  **Navigation Sidebar (Left):** Your categories.
2.  **Vault Dashboard (Right/Center):** The health of your vault. If this is red, you're doing it wrong.
3.  **Status Bar (Bottom):** Hotkeys and status messages.

## 🔐 Passwords (`KEY`)

The bread and butter of the operation. This screen manages your standard credentials (email, username, password).

### Features
* **Strength Meter:** As you type, the "Identity Inspector" evaluates your password using `zxcvbn`.
    * *Red:* "password123" (Please don't).
    * *Green:* "Correct-Horse-Battery-Staple" (Much better).
* **Notes:** Add context like "Security Question: Name of first pet" (Answer: `bobby_tables_drop_database`).
* **Identity Card:** Press **`V`** to see a stylized "ID Card" view of your credential. It serves no functional purpose other than looking cool.

## ⚙️ Environment Variables (`ENV`)

**For Developers.** This is arguably the killer feature. Stop DMing API keys to your coworkers.

* **Drag & Drop:** You can drag a `.env` file from your OS file manager and drop it onto the "Add/Edit" modal. We parse it instantly.
* **Masking:** Values like `AWS_SECRET_ACCESS_KEY` are masked by default, because shoulder surfers are everywhere (even in your home office).

> **Pro Tip:** If you commit a `.env` file to a public repo after using this tool, we reserve the right to judge you silently.

## 🆘 Recovery Codes (`SOS`)

**The Fail-Safe Protocol.**

This section is optimized for those massive blocks of text Google and GitHub give you when you enable 2FA.
* **Multi-line Support:** Paste the whole block. We handle the formatting.
* **Shoulder Surf Protection:** Codes are masked (`1234••••5678`) in the preview pane.

## 🎲 The Generator (`GEN`)

Stop mashing your keyboard to create "random" passwords. Humans are terrible random number generators.

Our generator uses a Cryptographically Secure Pseudo-Random Number Generator (CSPRNG).

### Modes
1.  **Strong Password:** `8k#mP9$v...` (Good for machines).
2.  **Passphrase:** `correct-horse-battery-staple` (Good for humans, XKCD approved).
3.  **PIN:** `7391` (Good for ATM cards).

## 📋 Clipboard Hygiene

When you copy a secret (Press **`C`**), PassFX starts a timer.
**After 30 seconds**, we wipe your clipboard.

If you try to paste your password into Slack after 31 seconds and get nothing, that's a feature, not a bug. It saved you from a security incident meeting.

---
*Next: [Command Reference](Command-Reference) for the hotkey warriors.*