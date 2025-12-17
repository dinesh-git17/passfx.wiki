# Welcome to PassFX

**PassFX** is a production-grade, terminal-based password manager (TUI) built for developers who trust code more than clouds. It provides a modern, keyboard-centric interface for managing your most sensitive data—passwords, credit cards, recovery codes, and environment variables—without ever sending a single byte over the network.

## Core Philosophy

We take a paranoid, "local-first" approach to security:
* **Offline Only:** No servers, no syncing, no "cloud backup." Your data stays on your machine.
* **Zero Knowledge:** If you lose your master password, your data is mathematically irretrievable.
* **Standard Primitives:** We rely on AES-256-CBC encryption (Fernet) and PBKDF2-HMAC-SHA256 key derivation.

## Key Features

* **Modern TUI:** Built on [Textual](https://textual.textualize.io/), featuring full mouse support, modal dialogs, and responsive layouts.
* **Versatile Storage:**
    * **Credentials:** Email/Password combinations.
    * **DevOps:** Environment variables (`.env`) and API keys.
    * **Recovery:** 2FA backup codes and financial data.
* **Clipboard Hygiene:** Automatic clipboard clearing after 30 seconds to prevent accidental leaks.
* **Secure Generator:** Robust generator for passwords, passphrases, and PINs using a CSPRNG.

## Project Status

PassFX is currently **v1.0.0** (Beta). It is stable enough for daily use, but as with all security tools, please maintain backups of your recovery keys.

## Getting Started

* **[Installation](Installation)**: Get set up via PyPI or source code.
* **[Quickstart](Quickstart)**: Learn how to initialize your vault and master password.
* **[User Manual](User-Manual)**: A comprehensive guide to managing your secrets.

---
*Maintained by the PassFX Team.*