# Configuration & Data

PassFX follows the Unix philosophy: we use simple files, hidden directories, and we don't touch the Windows Registry because we aren't monsters.

## Data Storage Location

All your data lives in one place. We don't scatter it across the system.

**Directory:** `~/.passfx/`

On a standard Linux/macOS system, this is in your home folder. On Windows, it's usually in `C:\Users\You\.passfx\`.

### The Files

Inside that directory, you will find two critical files.

1.  **`vault.enc`**
    * **What is it?** This is your actual database. It contains all your passwords, notes, and secrets.
    * **Format:** It is a JSON blob encrypted with Fernet (AES-256-CBC).
    * **readability:** Zero. If you try to `cat` this file, your terminal will just scream binary at you.

2.  **`salt`**
    * **What is it?** A 16-byte random value generated when you first created your vault.
    * **Purpose:** It is used to derive your encryption key from your Master Password.
    * **Criticality:** **EXTREME.**

## The "Salt" Architecture

We store the salt separately from the vault.

* **Why?** It adds a slight annoyance to attackers who drag-and-drop your `vault.enc` but forget the `salt`.
* **The Risk:** If you copy your `vault.enc` to a new computer but forget the `salt`, **you cannot unlock your vault.** Even with the correct password, the math will yield the wrong key.

> **Developer Note:** If you lose the salt, your `vault.enc` becomes a statistically perfect random number generator. Useful for simulations, useless for logging into Netflix.

## Backup Strategy

Since we don't have a cloud (there is no cloud, only other people's computers), **you** are the sysadmin. You must manage your own backups.

### How to Backup
Copy the entire `~/.passfx/` folder to a secure location (encrypted USB drive, YubiKey, or a printed QR code if you are feeling adventurous).

**Rule #1:** Backup `vault.enc` AND `salt` together.
**Rule #2:** Do not upload them to public GitHub repositories. We catch people doing this weekly. Don't be that person.

## Exporting Data

Sometimes you need to leave. We get it. Maybe you want to move to a cloud manager because you enjoy living dangerously.

Navigate to **Settings** (`/set`) to access exports.

### 1. JSON Export (Decrypted)
* **Output:** A plain text JSON file containing EVERYTHING.
* **Security:** None. Zero. Zilch.
* **Warning:** Treat this file like a live hand grenade. If you save it to your desktop as `passwords.json` and then share your screen on Zoom, you will have a bad time. Delete it immediately after use.

### 2. CSV Export
* **Output:** A Comma-Separated Values file.
* **Purpose:** Importing into legacy managers (LastPass, KeePass).
* **Limitations:** Complex data (notes, recovery codes) might get mangled by the CSV format, because CSV is a terrible format that refuses to die.

## Importing Data

We currently support importing **PassFX JSON** backups.

* **Strategy:** Merge.
* **Conflict Resolution:** If an ID matches, we overwrite the local entry. If it doesn't, we create a new one.
* **Encryption:** Data is encrypted immediately upon import. We don't leave the JSON hanging around in memory longer than necessary.

---
*Next: [Security Architecture](Security-Architecture) for the cryptographers.*