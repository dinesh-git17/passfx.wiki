# Contributing

**"Code is liability. Less code is better code. Secure code is the only code."**

We welcome contributions to PassFX, but we are—to put it mildly—extremely picky. We are building a security tool, not a TODO app. If we merge bad code, real people lose real data.

## 1. The "Zero Broken Windows" Policy

We enforce strict quality gates. Our CI pipeline is not a suggestion; it is a law.

* **Pylint Score:** Must be **10.0/10**. Not 9.98. Not "it's just a warning." 10.0.
* **Formatting:** `black` and `isort` are enforced. We don't care about your opinion on trailing commas.
* **Type Hinting:** Python 3.10+ types are mandatory. `Any` is treated with extreme suspicion.

## 2. Setting Up Your Environment

Don't just `pip install` and hope for the best.

```bash
# 1. Clone the repo
git clone [https://github.com/dinesh-git17/passfx.git](https://github.com/dinesh-git17/passfx.git)
cd passfx

# 2. Install in editable mode
pip install -e .

# 3. Install development tooling (The Enforcers)
pip install black pylint isort pre-commit

# 4. Install pre-commit hooks (MANDATORY)
pre-commit install
```

**Note:** If you try to commit without installing `pre-commit`, the `attribution_guard.py` script will likely yell at you in CI. Save yourself the embarrassment.

## 3. The Attribution Guard & AI Policy

We have a custom script (`scripts/attribution_guard.py`) that scans all commits.
* **Purpose:** To prevent accidental inclusion of LLM attribution headers, "As an AI language model" phrases, and other copy-paste artifacts.
* **Policy:** We are fine with you using AI to learn or debug (see `CLAUDE.md`), but **you must understand every line you commit.** If you copy-paste code you don't understand, you are introducing a security vulnerability.

## 4. Running Tests

We use `pytest`.

```bash
pytest
```

If your change breaks existing tests, fix them. If your change adds new functionality, add new tests. If your change lowers our coverage, explain why.

## 5. Submitting a Pull Request

1.  **Branch:** Create a feature branch. Do not push to `main` (you can't anyway, it's protected).
2.  **Title:** Use [Conventional Commits](https://www.conventionalcommits.org/) (e.g., `feat: add export to xml`, `fix: resolve crash on startup`).
3.  **Description:** Fill out the PR template. If you delete the "Security Considerations" section, we will close your PR without reading it.

## 6. Where to Start?

Check the "Issues" tab.
* **Good First Issue:** simple UI tweaks, documentation.
* **Help Wanted:** larger features.
* **Security:** If you find a security bug, **DO NOT** open a PR. See [Security Policy](Security-Architecture).

---
*Next: [Roadmap](Roadmap) to see where this ship is sailing.*