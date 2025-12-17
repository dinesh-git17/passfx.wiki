# Installation

PassFX is a Python-based application. It is designed to run on any operating system that supports Python, provided you aren't living in the past.

## Prerequisites

* **Python 3.10** or higher is **required**. (If you are still on 2.7, we can't help you, and neither can Guido).
* **Pip** (Python Package Installer).

## Option 1: Install from PyPI (Recommended)

For most users, installing the stable release from PyPI is the best option. It's quick, clean, and painless.

```bash
pip install passfx
```

*Note: Depending on your system configuration (looking at you, Debian), you may need to use `pip3` instead of `pip`.*

## Option 2: Install from Source

If you want to contribute to development or simply enjoy living on the edge with the latest nightly builds:

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/dinesh-git17/passfx.git](https://github.com/dinesh-git17/passfx.git)
   cd passfx
   ```

2. **Install in editable mode:**
   This allows you to modify the code and see changes immediately. Perfect for when you find a bug and think, "I can fix that in 5 minutes" (3 hours later...).
   ```bash
   pip install -e .
   ```

## Verification

Once installed, verify that PassFX is available in your path by running:

```bash
passfx
```

If the application launches or prompts you for a master password, you're in.

### Troubleshooting Path Issues
If your shell says `command not found: passfx`, your Python script directory is likely not in your `PATH`.
* **Linux/Mac:** Check `~/.local/bin`.
* **Windows:** It's complicated, but usually in `%APPDATA%\Python`.
* **Universal Solution:** Google it, or restart your terminal and hope for the best.