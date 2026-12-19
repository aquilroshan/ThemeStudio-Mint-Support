# Theme Studio for Linux Mint (Cinnamon) — Support & Issue Tracker

This is the public issue tracker for **Theme Studio for Linux Mint (Cinnamon Edition)**, a standalone desktop theming app for **Linux Mint 27 ("Adrien", Cinnamon 6.8)** and **Linux Mint 22.x (Cinnamon 6.2–6.6)** on both X11 and Wayland. The app's source code is private and lives elsewhere — this repository exists so customers can report bugs and request features.

## Report a bug or request a feature

1. Go to the [Issues](../../issues) tab.
2. Search first — someone may have already reported it.
3. Click **New issue** and pick a template:
   - **Bug report** — something is broken or behaving unexpectedly.
   - **Feature request** — an idea for something new.

## Before reporting a bug

Please have this information ready:

- **Theme Studio version** — run `./theme-studio.sh --version`
- **Linux Mint version** — run `cat /etc/linuxmint/info`
- **Cinnamon version** — run `cinnamon --version`
- **Session type** — run `echo "$XDG_SESSION_TYPE"` (`x11` or `wayland`)
- **What you did, what happened, what you expected**

Screenshots and terminal output (`~/.cache/theme-studio-mint/gui.log`) are a big help.

## What NOT to post here

- No license keys, purchase details, or personal information.
- No re-uploads of the app's data pack or proprietary files.
- For purchase/billing questions, contact `linuxtexcourse@gmail.com` directly.
