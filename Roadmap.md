# Roadmap

**"Plans are useless, but planning is indispensable."** — *Dwight D. Eisenhower (who definitely didn't use a password manager).*

PassFX is a community-driven project. We prioritize security and stability over shiny new features. That said, we do have a vague idea of where we are going.

## 🚧 Current Status: v1.0.0 (Beta)

We are currently in **Beta**. This means:
* The core cryptographic architecture is stable.
* The file format (`vault.enc` + `salt`) is frozen and backward-compatible.
* We are actively hunting for edge cases in the TUI (Terminal User Interface).

## 🔮 Coming Soon (Short Term)

These features are actively being researched or coded.

### 1. Encrypted Exports
* **The Goal:** Allow users to export their vault to a portable, encrypted file that can be imported into another PassFX instance.
* **Why:** Currently, you have to move the raw `vault.enc` and `salt` manually. We want a safer, user-friendly `passfx export --encrypted` command.
* **Status:** Planned.

### 2. PGP Key Support
* **The Goal:** Publish an official PGP key for the project.
* **Why:** So you can verify releases and send us encrypted hate mail (or bug reports) securely.
* **Status:** Key generation in progress (See Security Policy).

### 3. "Self-Destruct" Mode
* **The Goal:** A configurable "Duress Password."
* **Mechanism:** If you type this specific password, the vault unlocks a *fake* empty vault (or just wipes the real one, depending on how dramatic you want to be).
* **Status:** Under consideration.

## 🔭 The Horizon (Long Term)

These are features we *might* do, if we get enough coffee.

* **YubiKey / Hardware Token Support:** Unlocking the vault with a physical key instead of just a master password. (Requires extensive testing with `fido2` libraries).
* **SSH Agent Integration:** Using PassFX to serve SSH keys to your terminal session.
* **One-Time Password (OTP) Generation:** Generating TOTP codes (like Google Authenticator) directly in the TUI.

## ⛔ The "WontFix" Pile (Never)

Do not ask for these. We will close the issue.

* **Cloud Sync:** We will never add network code to PassFX. If you want sync, use `git`, `rsync`, or a USB drive taped to a carrier pigeon.
* **Browser Extension:** Browsers are security nightmares. We stay in the terminal.
* **Rewrite in Rust:** We love Rust, but we are writing Python right now. (Unless someone wants to maintain a parallel fork, in which case, godspeed).
* **AI Auto-Fill:** We do not want an LLM hallucinating your banking credentials.

---
*This document is a living wish list. Timelines are subject to change based on maintainer sleep schedules.*