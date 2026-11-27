# Gemini Auto Select

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Version](https://img.shields.io/badge/version-1.0.0-green.svg)](#installation)

Automatically select your preferred **Google Gemini model** and **thinking level** whenever you open a new chat—then close the menu and focus the prompt box so you can start typing immediately.

## Features

- **Model & Thinking Level Presets:** Automatically applies your preferred model (e.g., `Fast`, `Thinking`, `Pro`) and thinking level (e.g., `High`, `Medium`, `Low`) on new chats.
- **Zero-Click Skip:** Checks the current selection first and does nothing if your preferred settings are already active.
- **Instant Ready-to-Type Focus:** Closes the picker overlay and focuses the prompt input when done.
- **Non-Intrusive Takeover:** Aborts immediately if you start typing or click the model picker yourself.
- **SPA & Shortcut Aware:** Triggers on fresh page loads, multi-account URLs (`/u/0/app`, `/u/1/app`, etc.), **New Chat** button clicks, and `Ctrl+Shift+O` / `Cmd+Shift+O`.
- **Lightweight:** Zero background polling; defers execution in background tabs until they become visible.

## Installation

1. Install a userscript manager such as [Violentmonkey](https://violentmonkey.github.io/) or [Tampermonkey](https://www.tampermonkey.net/).
2. **[Click here to install the userscript](https://raw.githubusercontent.com/w6a8w8/Gemini-Auto-Select/main/gemini-auto-select.user.js)**.
3. Confirm installation in your userscript manager and reload `gemini.google.com`.

## Usage & Configuration

By default, no model or thinking level is set until you configure one.

1. Open [Google Gemini](https://gemini.google.com/).
2. Click your userscript manager's toolbar icon and select **`Gemini Auto Select: Configure`**.
3. Enter your desired **model** and **thinking level** names as shown in Gemini's menu (leave either field blank to skip it).

### Menu Commands

| Command | Description |
| :--- | :--- |
| `Gemini Auto Select: Configure` | Set or update your default model and thinking level, then apply immediately. |
| `Gemini Auto Select: Run Now` | Manually trigger selection on the current page. |
| `Gemini Auto Select: Toggle Debug Logs` | Enable or disable `[Gemini Auto Select]` console logs for troubleshooting. |

## Troubleshooting

Google periodically updates Gemini's web UI, which can occasionally change menu labels or DOM selectors. If auto-selection stops working:

1. Verify that your configured names match the exact labels currently shown in Gemini's model picker.
2. Enable **`Gemini Auto Select: Toggle Debug Logs`**, open your browser's DevTools Console, and run **`Gemini Auto Select: Run Now`**.
3. Open an issue with the `[Gemini Auto Select]` console output and your browser/userscript manager version.

## Privacy & Permissions

- Runs **only** on `https://gemini.google.com/*`.
- Makes **no external network requests** and collects no telemetry.
- Uses `GM_getValue`, `GM_setValue`, and `GM_registerMenuCommand` strictly to store your preferences locally and expose menu controls.

## License

Released under the [MIT License](LICENSE).