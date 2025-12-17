# Security Architecture

**"Paranoia is just a professional courtesy we extend to your data."**

We built PassFX because we didn't trust the cloud. Then we realized we barely trust our own computers. This document explains exactly how we secure your secrets, what math we use, and where the bodies are buried (figuratively).

## 1. The Zero-Knowledge Promise

PassFX is **Zero-Knowledge**. This is a fancy way of saying: **"We know nothing."**

* We do not know your Master Password.
* We do not know what is in your vault.
* We do not have a "Forgot Password" button.
* If you email us asking to unlock your vault, we will politely reply with a shrug emoji 🤷.

## 2. Cryptographic Primitives

We do not "roll our own crypto." Rule #1 of crypto club is: **Don't write your own crypto.** We use the Python `cryptography` library, which is maintained by people much smarter than us.

### Encryption: Fernet (AES-256-CBC)
Your data is encrypted using **Fernet**, a symmetric encryption recipe.
* **Algorithm:** AES-256 in CBC mode.
* **Integrity:** HMAC-SHA256 (prevents tampering).
* **IV (Initialization Vector):** Randomly generated for every save.

### Key Derivation: PBKDF2
Your Master Password is not the encryption key. That would be too easy. We derive the key using **PBKDF2-HMAC-SHA256**.
* **Iterations:** 480,000.
* **Why?** To make brute-forcing slow and expensive. We want to make your GPU cry.

### Randomness
All secrets (IVs, salts, generated passwords) are created using Python's `secrets` module (CSPRNG). We do not use `random.random()`, because that is determined by the system clock and is about as secure as a screen door on a submarine.

## 3. The Architecture of Paranoia

### The Split-Brain Storage
As mentioned in [Configuration](Configuration-and-Data), we split your vault into two files:
1.  `~/.passfx/vault.enc` (The Payload)
2.  `~/.passfx/salt` (The Key Ingredient)

To decrypt the vault, an attacker needs **The File + The Salt + The Password**.
If they steal just the `vault.enc`, they can't even begin to guess your password because they don't know the salt.

### Memory Hygiene
While PassFX is running, your secrets exist in RAM.
* **Auto-Lock:** If you quit (`Q`), we dump the memory.
* **Clipboard:** We wipe the clipboard after 30 seconds.
* **Limitations:** We cannot *guarantee* that the OS hasn't swapped your RAM to disk (swap file). If you are truly paranoid, disable swap or encrypt your entire hard drive.

## 4. Threat Model (What we CANNOT fix)

We protect you from a lot, but we aren't wizards.

| Threat | Status | Explanation |
| :--- | :--- | :--- |
| **Server Hack** | ✅ Protected | We don't have servers. |
| **Laptop Theft** | ✅ Protected | Without the password, the file is noise. |
| **Network Sniffing** | ✅ Protected | We never open a network socket. |
| **Keyloggers** | ❌ **VULNERABLE** | If malware records your keystrokes, they get your master password. Game over. |
| **$5 Wrench** | ❌ **VULNERABLE** | If someone hits you with a wrench until you tell them the password, cryptography cannot save you. |
| **Shoulder Surfing** | ⚠️ Mitigated | We mask passwords on screen, but tell your coworker to back off. |

---
*Next: [Troubleshooting & FAQ](Troubleshooting-and-FAQ) for when things go wrong.*