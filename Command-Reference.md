# Command Reference

**"Real developers don't click."** — *Anonymous (probably a Vim user)*

PassFX is optimized for speed. If you find yourself reaching for the mouse, we haven't failed you—you have failed yourself. Here is the complete cheat sheet for navigating the vault at the speed of thought.

## ⌨️ Global Hotkeys

These work everywhere. Memorize them, or suffer the indignity of clicking buttons like a mere mortal.

| Key | Action | Context |
| :--- | :--- | :--- |
| **`TAB`** | Next Field | Cycles focus forward. |
| **`Shift+TAB`** | Previous Field | Cycles focus backward. |
| **`Enter`** | Select / Submit | Opens the selected item or saves the form. |
| **`ESC`** | Back / Cancel | Closes modals or goes up one menu level. |
| **`Q`** | Quit | Instantly locks the vault and terminates the process. |
| **`?`** | Help | Shows the help overlay (which you clearly don't need). |
| **`/`** | Focus Terminal | Jumps straight to the internal command line. |

## 🗃️ Data Management

When viewing lists (Passwords, Envs, Recovery Codes), these keys control your destiny.

| Key | Action | Description |
| :--- | :--- | :--- |
| **`A`** | **Add** | Create a new entry. |
| **`E`** | **Edit** | Modify the selected entry (because typos happen). |
| **`D`** | **Delete** | Nuke the entry. (Prompts for confirmation, we aren't savages). |
| **`V`** | **View** | Open the "Inspector" modal (Read-only mode). |
| **`C`** | **Copy** | Copy the secret to clipboard. Starts the 30s self-destruct timer. |

## 💻 System Terminal Commands

Press **`/`** to enter the "System Terminal" at the bottom of the screen. It supports slash commands, because buttons take up too much screen real estate.

| Command | Destination |
| :--- | :--- |
| **`/key`** | **Passwords** (Standard credentials). |
| **`/env`** | **Environment Variables** (DevOps secrets). |
| **`/sos`** | **Recovery Codes** (The "Oh no" codes). |
| **`/crd`** | **Credit Cards** (Financial ruin). |
| **`/pin`** | **PINs** (4-digit secrets). |
| **`/gen`** | **Generator** (Create new entropy). |
| **`/set`** | **Settings** (Import/Export). |
| **`/exit`** | **Quit** (Same as pressing `Q`). |

> **Note:** Commands are case-insensitive. We know you hold `Shift` too long sometimes.

---
*Next: [Configuration & Data](Configuration-and-Data) for the sysadmins.*