# Quickstart

Welcome to the vault. This guide will get you from "zero" to "secured" faster than you can explain to your PM why the Jira ticket isn't moved yet.

## 1. Launch the Application

Open your terminal (the place where you actually do work) and run:

```bash
passfx
```

## 2. The First Run (Initialization)

Since this is your first time, PassFX will realize you don't have a vault and ask you to create a **Master Password**.

### ⚠️ IMPORTANT WARNING ⚠️
**We do not store your Master Password.**
We hash it, salt it, and then forget it.

If you lose this password:
1.  We cannot recover your data.
2.  Your data is gone.
3.  Seriously, it's just random bytes at that point.

**Do not** use `password123`, `admin`, or your cat's name. Use a passphrase. (See: [xkcd 936](https://xkcd.com/936/)).

## 3. The Command Center

Once unlocked, you are greeted by the **Security Command Center**. It looks like a dashboard, but cooler because it's in ASCII.

* **Left Sidebar:** Your navigation menu (`Passwords`, `Env Vars`, `Recovery Codes`).
* **Main Area:** The content view.
* **Bottom Bar:** Essential hotkeys.

## 4. Basic Navigation

PassFX is a TUI (Terminal User Interface). While it *supports* the mouse (click away, you animal), it is designed for keyboard efficiency.

| Key | Action | Notes |
| :--- | :--- | :--- |
| **`TAB`** | Move focus forward | Just like the web, but without the cookie banners. |
| **`Shift+TAB`** | Move focus backward | Go back, you missed a spot. |
| **`Enter`** | Select / Submit | "Make it so." |
| **`Esc`** | Cancel / Back | The "get me out of here" button. |
| **`Q`** | Quit | Instantly locks the vault and exits. |

## 5. Adding Your First Secret

1.  Navigate to **Passwords** (use Arrow keys or Mouse).
2.  Press **`A`** (for Add).
3.  Fill in the details.
    * *Pro Tip:* Use the **Generate** button to create a password that actually looks like security.
4.  Select **Save**.

Congratulations. You are now more secure than 90% of the internet.

---
*Next: Read the [User Manual](User-Manual) to become a power user.*