# Password Time-Machine — Nightshade Labs

[![Zero Backend](https://img.shields.io/badge/backend-none-10b981?style=flat-square)](#architecture--modules)
[![Offline Capable](https://img.shields.io/badge/offline-capable-10b981?style=flat-square)](#quick-start)
[![Privacy](https://img.shields.io/badge/raw%20input-never%20stored-0f172a?style=flat-square)](#privacy--security)

A zero-backend, offline-capable, single-file passphrase horizon simulator built with semantic HTML5, Tailwind CSS (via CDN), and Vanilla JavaScript. It shows how a passphrase's estimated crack horizon shifts across attacker compute years, threat models, and structural/dictionary penalties—without ever sending, storing, or encoding raw user input.

> **Illustrative Model Disclaimer:** Crack-time estimates use simplified offline compute curves and heuristic penalties. They **do not** cover phishing, MFA bypass, credential stuffing, rate-limit evasion, or breach reuse.

## Features

- **Privacy & Input Hygiene**
  - 100% client-side execution with no network calls, keystroke analytics, or `localStorage` persistence of the raw passphrase.
  - Show/hide visibility toggle, paste warning banner, and a local `crypto.getRandomValues`-backed Diceware generator.
  - Safe one-click demo scenarios (`Summer2025!`, `P@ssw0rd123`, `qwertyuiop123`, `4-word diceware`).
- **Penalty-Aware Scoring Engine**
  - Base length and character-pool entropy calculation.
  - Leet/symbol normalization (`@ -> a`, `3 -> e`, `1/! -> i`, `0 -> o`, `$ -> s`, `7 -> t`) prior to substring checks.
  - Offline checks for common words, years (`1990–2030`), repeated runs (e.g., `aaa`), keyboard/sequence walks, and predictable `Capitalize + digits + symbol` cadence.
  - Hash-mode presets (**Online Throttled**, **Slow KDF**, **Fast / Leaked Hash**) plus a custom guesses/sec override.
- **Time-Travel & Compute Horizon**
  - Scrubber for **Compute Horizon Year** (`2020–2045`, including retrospective checks) and **Attacker Tier** (**Consumer GPU**, **Rig Cluster**, **Nation-Scale**).
  - Configurable shelf-life threshold with an estimated expiration year banner.
- **Visualizations & Diff Inspector**
  - Side-by-side horizon cards (**Selected Year**, **+5 Years**, **+15 Years**) with risk badges.
  - Responsive logarithmic crack-time `<canvas>` curve assuming ~15%/yr compounding compute efficiency & scale.
  - **What Changed** inspector showing bit deltas and horizon shifts across edits.
- **Sanitized Export & Preset Links**
  - Copy-to-clipboard **Policy Snapshot** in Markdown or JSON (aggregate metrics, triggered penalty IDs, shelf-life year, and horizons only).
  - Shareable `#preset=<hashMode>-<tier>-<year>` links that never encode user input.

## Quick Start

No build step or server is required:

1. Open `password-time-machine.html` directly in any modern browser.
2. Type a passphrase, click **Generate Diceware**, or pick one of the demo scenarios.
3. Adjust the hash mode, attacker tier, custom rate override, shelf-life threshold, or year scrubber.

## Architecture & Modules

Everything lives in `password-time-machine.html` with a dark-mode slate/emerald Nightshade Labs aesthetic:

- **Wordlists & Presets:** Offline Diceware list, common word set, keyboard walks, hash-mode rates, and tier multipliers.
- **State:** In-memory `state` object (no raw passphrase persistence).
- **Scoring Engine:** `normalizeLeet`, `computePoolSize`, and `scorePassphrase`.
- **Compute Horizons:** `getGuessesPerSecond`, `estimateCrackSeconds`, `estimateShelfLifeYear`, and `getRiskBadge`.
- **Generator:** `generateDicewarePassphrase`.
- **Visualization:** `drawCrackCurve` on HTML5 Canvas.
- **Export & Routing:** `buildSnapshot` (Markdown/JSON) and `applyPresetFromHash`.

## Privacy & Security

- Treat browser-based evaluators with caution on production credentials; use the local Diceware generator for live demos or training.
- The clipboard copy helper falls back to a temporary `<textarea>` + `execCommand('copy')` for broad offline/file-protocol compatibility.

## Contributing & License

- Contributions that keep the app single-file, zero-backend, and free of external runtime telemetry are welcome.
- Add your preferred license (such as MIT or Apache-2.0) in a `LICENSE` file before publishing.
