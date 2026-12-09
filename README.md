<div align="center">

![HandleVault accdial No. 3 Banner](./assets/accdial-banner.svg)

# accdial · No. 3 — Accounting, Finance & Bookkeeping Dial

**Local-first double-wheel pacing dial for period cut-off & closing dates, ledger reconciliation, billing/tax preparation, and financial report sign-off.**

[![Open Live View](https://img.shields.io/badge/Open_Live_View-Launch_accdial-4c6e44?style=for-the-badge&logo=googlechrome&logoColor=white)](https://ais-pre-ungt62wgie6ut2qjvloap2-862312605417.asia-southeast1.run.app)
[![License: MIT](https://img.shields.io/badge/License-MIT-3f623a?style=for-the-badge)](./LICENSE)
[![Storage: Local-First](https://img.shields.io/badge/Storage-localStorage_Only-0f766e?style=for-the-badge)](#local-first-persistence--privacy)
[![Runtime: Node.js](https://img.shields.io/badge/Runtime-Node.js_22_/_Static_HTML-1d4ed8?style=for-the-badge)](#quick-start-bash)

[Open Live View](https://ais-pre-ungt62wgie6ut2qjvloap2-862312605417.asia-southeast1.run.app) · [Features](#features) · [Pacing Modes](#pacing-modes--profiles) · [Themes](#surface-tone-themes) · [Quick Start (Bash)](#quick-start-bash) · [License](./LICENSE)

</div>

---

## Live View

- **Open Live View (Hosted)**: [https://ais-pre-ungt62wgie6ut2qjvloap2-862312605417.asia-southeast1.run.app](https://ais-pre-ungt62wgie6ut2qjvloap2-862312605417.asia-southeast1.run.app)
- **Local Development Server**: `http://localhost:3000` (after running `npm run dev`)
- **Zero-Server Option**: Open `index.html` directly in any modern browser.

---

## Interface Preview

![accdial No. 3 Interface Preview](./assets/accdial-dial-preview.svg)

---

## Features

- **Double-Wheel Tactile Dial**:
  - **Outer Stage Ring** (`24` ticks at `15°` increments) steps your **Target Anchor Date** forward or backward by 1 day per detent.
  - **Inner Checkpoint Ring** displays all 4 calculated milestone dates around the hub and can be dragged independently to shift the **Audit & Review Buffer** (`-7d` to `+14d`).
  - **Center Hub Button** displays the active mode icon, short date (`Dec 18`), ISO date (`2026-12-18`), and steps `+1` day on tap.
- **4 Finance & Bookkeeping Modes** with 2 cycle profiles each (`Monthly Close` vs `Quarterly / YE`, `Bank & Subledger` vs `Multi-Account`, etc.).
- **Audit & Review Buffer Shift (`-7d` to `+14d`)**: Adjusts every milestone offset simultaneously via slider or inner ring rotation.
- **One-Click Close & Sign-Off Brief**: Generates a structured plain-text summary of the active mode, profile, anchor date, buffer, and all 4 checkpoint dates ready to paste into Slack, email, or closing checklists.
- **Soft Tactile Audio Tick**: Synthesized Web Audio API click feedback (`🔊 Soft Tick` / `🔇 Muted`) with zero external audio files.
- **100% Local-First**: Zero trackers, zero external API calls, and automatic state persistence via `localStorage`.

---

## Pacing Modes & Profiles

Each mode computes 4 date checkpoints relative to your chosen anchor date plus any buffer shift (`-7d` to `+14d`):

| Mode | Profiles | Default Anchor | Checkpoint Offsets (Days) | Checkpoints Generated |
| :--- | :--- | :--- | :--- | :--- |
| **01 Cut-Off / Close** (`🔒`) | `Monthly Close` / `Quarterly / YE` | Today `+10d` | `[-5, -2, 0, +3]` / `[-10, -4, 0, +5]` | Transaction Cut-Off · Accruals & Adjustments · Period Closing Date · Trial Balance Tie-Out |
| **02 Ledger Recon** (`⚖️`) | `Bank & Subledger` / `Multi-Account` | Today `+7d` | `[-4, -2, 0, +2]` / `[-7, -3, 0, +3]` | Statements & Subledgers · Entry Matching & Aging · Reconciliation Target · Workpaper & Sign-Off |
| **03 Billing & Tax Prep** (`🧾`) | `Billing & VAT` / `Tax Prep Pack` | Today `+14d` | `[-7, -3, 0, +2]` / `[-14, -5, 0, +3]` | Billing & Tax Source Pull · Schedules & Tax Check · Billing / Tax Prep Target · Dispatch & Filing Proof |
| **04 Report Sign-Off** (`✍️`) | `Mgmt Pack` / `Exec / Audit Sign-Off` | Today `+5d` | `[-3, -1, 0, +2]` / `[-6, -2, 0, +2]` | Statement & Pack Draft · Reviewer Walkthrough · Report Sign-Off Date · Distribution & Vault Lock |

---

## Surface Tone Themes

Switch palettes anytime from the **Surface Tone** strip (`data-theme` attribute, persisted locally):

![accdial Surface Tone Themes](./assets/accdial-themes-preview.svg)

| Theme ID | Display Name | Primary Accent | Page Surface |
| :--- | :--- | :--- | :--- |
| `matcha_vault` | **Matcha Vault** *(default)* | `#4c6e44` | `#f3f6f1` |
| `slate_pro` | **Slate Teal** | `#0f766e` | `#f4f6f9` |
| `navy_ops` | **Navy Ops** | `#1d4ed8` | `#f1f5f9` |
| `amber_ledger` | **Amber Ledger** | `#b45309` | `#fafaf9` |

---

## Controls & Keyboard Shortcuts

| Interaction | Action |
| :--- | :--- |
| **Drag Outer Wheel** | Rotate clockwise (`+1 day` / `15°`) or counter-clockwise (`-1 day` / `15°`) |
| **Drag Inner Ring** | Shift Audit & Review Buffer (`-7d` to `+14d`) |
| **Tap Center Hub** | Advance anchor date by `+1` day |
| **`◀ -1 Day` / `+1 Day ▶`** | Step anchor date by `-1` or `+1` day |
| **Date Input** | Jump directly to any calendar anchor date |
| **Reset Anchor** | Restore default anchor offset and reset buffer to `0d` |
| **`ArrowRight` / `ArrowUp`** | *(When dial is focused)* Step `+1` day |
| **`ArrowLeft` / `ArrowDown`** | *(When dial is focused)* Step `-1` day |

---

## Quick Start (Bash)

### 1. Clone and Run with Node.js / Express (Port 3000)

```bash
# Clone the repository
git clone https://github.com/handlevault-official/accDial-Finance-Bookkeeping.git
cd accDial-Finance-Bookkeeping

# Install dependencies (express)
npm install

# Start the local server on http://0.0.0.0:3000
npm run dev
```

### 2. Available npm Scripts

```bash
# Development server (port 3000)
npm run dev

# Production start (port 3000 or $PORT)
PORT=3000 npm start

# Verify server syntax (build & lint checks)
npm run build
npm run lint
```

### 3. Alternative Static Serve (No `npm install` Required)

Because `index.html` is completely self-contained, you can also serve it with any static file server or open it directly:

```bash
# Option A: Python 3 built-in HTTP server
python3 -m http.server 3000

# Option B: Node.js one-liner via npx
npx --yes serve -l 3000 .

# Option C: Open directly in your default browser (macOS / Linux)
open index.html 2>/dev/null || xdg-open index.html
```

---

## Project Structure

```text
accDial-Finance-Bookkeeping/
├── .github/
│   └── FUNDING.yml                 # Ko-fi funding configuration
├── assets/
│   ├── accdial-banner.svg          # Project hero banner
│   ├── accdial-dial-preview.svg    # Interface & checkpoints preview
│   └── accdial-themes-preview.svg  # Surface tone theme swatches
├── .gitignore                      # Git ignore rules for Node.js & OS files
├── index.html                      # Self-contained single-file app (HTML + CSS + JS)
├── server.js                       # Express static server (0.0.0.0:3000)
├── package.json                    # Project manifest and npm scripts
├── metadata.json                   # App metadata
├── LICENSE                         # MIT License
└── README.md                       # Documentation
```

---

## Local-First Persistence & Privacy

All preferences and per-mode pacing states are stored strictly in your browser's `localStorage` under the key:

```text
handlevault_accdial_no3_v1
```

Stored fields include `activeMode`, `theme`, `soundEnabled`, and per-mode `{ anchor, stepIndex, rotation, subOption, bufferDays }`. No data is transmitted to any backend or third-party analytics service.

---

## License

Licensed under the **MIT License**. See [`LICENSE`](./LICENSE) for the full text.

Copyright © 2026 Builder behind Crisp Suite & HandleVault tools.

## Support

If `accdial` helps your close workflow, you can support HandleVault via [Ko-fi](https://ko-fi.com/handlevault).
