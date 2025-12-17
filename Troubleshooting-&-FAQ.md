# Troubleshooting & FAQ

**"It works on my machine."** — *Every developer, ever.*

If it doesn't work on yours, you have come to the right place. Here are the solutions to problems you might encounter, and answers to questions we get tired of answering.

## 🔧 Common Issues

### "Command not found: passfx"
**The Symptom:** You typed `passfx` and your terminal acted like it didn't know you.
**The Cause:** Your Python `bin` directory is not in your system `PATH`.
**The Fix:**
1.  Find where pip installs things. (Try `python3 -m site --user-base` and look for a `bin` folder).
2.  Add that folder to your shell config (`.bashrc`, `.zshrc`).
3.  Restart your terminal.
4.  Blame your OS.

### "My clipboard isn't clearing!"
**The Symptom:** You copied a password 5 minutes ago, and you can still paste it.
**The Cause:** You might be using a clipboard manager that "helpfully" saves history (e.g., Klipper, Ditto).
**The Fix:**
* Configure your clipboard manager to ignore PassFX.
* **Linux Users:** Ensure you have `xclip` or `wl-copy` installed. Pyperclip (our backend) needs system tools to talk to the clipboard.

### "I see weird boxes instead of icons."
**The Symptom:** The UI looks like a glitched Matrix level.
**The Cause:** Your terminal font doesn't support Nerd Fonts or Unicode symbols.
**The Fix:** Install a patched font (like Fira Code Nerd Font) and configure your terminal to use it. We use fancy icons because we have style.

## ❓ Frequently Asked Questions (FAQ)

### Q: I forgot my Master Password. Can you reset it?
**A:** **No.**
We hash your password 480,000 times. We don't store the password. We don't have a backdoor.
Unless you have a quantum computer lying around, your data is gone. We recommend crying, then checking if you wrote it down on a sticky note (which you shouldn't have).

### Q: Is there a cloud sync feature?
**A:** No.
"The Cloud" is just a marketing term for "Someone else's computer." We don't trust someone else's computer.
**If you want sync:** Use Syncthing, `rsync`, or Git (private repo only, please). But that is *your* responsibility.

### Q: Where is my data actually stored?
**A:** In your home directory: `~/.passfx/`.
* **Windows:** `%USERPROFILE%\.passfx\`
* **Linux/Mac:** `~/.passfx/`

### Q: Is this safer than Chrome's password manager?
**A:** Chrome is a web browser that sells ads. PassFX is a vault that does nothing but hold secrets. You do the math.

### Q: Can I use this on my phone?
**A:** If you are hardcore enough to use **Termux** on Android or **iSH** on iOS, then yes. Otherwise, no. We don't do app stores.

---
*Next: [Contributing](Contributing) for those brave enough to look at the code.*