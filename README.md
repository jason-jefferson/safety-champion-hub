# Safety Champion Hub

A mobile-first, zero-build web application built for delivery-station **Safety Champions** to run solo floor walks, track stow readiness, grade end-of-stow quality, log associate recognitions and safety warnings, manage cold-weather/rain PPE checkouts, and generate end-of-shift handoff reports.

**Live App:** [jason-jefferson.github.io/safety-champion-hub](https://jason-jefferson.github.io/safety-champion-hub/)

---

## Screenshots

### Stow Card Tracker (Desktop)
![Stow Card Tracker — Desktop](docs/screenshots/stow-tracker-desktop.png)

### End-of-Stow Audit Scorecard & Aisles (Desktop)
![End-of-Stow Audit Scorecard & Aisles — Desktop](docs/screenshots/audit-scorecard-desktop.png)

### Shift Grade History & Trend Chart (Desktop)
![Shift Grade History & Trend Chart — Desktop](docs/screenshots/audit-history-desktop.png)

### Mobile Floor-Walk View with Sticky Bottom Dock (390px)
<img src="docs/screenshots/mobile-floor-walk.png" alt="Mobile Floor-Walk View with Sticky Bottom Dock — 390px" width="360" />

> *Note: Screenshots use safe offline demo data (no live Firestore records or real associate names).*

---

## Modules & Features

### 1. Stow Cart & Jiffy Bin Tracker
- Tracks **60 required aisles** across Clusters **G, E, D, and C** plus **27 optional Pick-to-Buffer (P2B) aisles** across Clusters **B and A**.
- Fast 3-button row per aisle (`Ready`, `Cart`, `Jiffy Bin`) with neutral unchecked states, cluster collapse/expand, `Missing Only` filtering, and one-tap **Mark All Cart + Bin** per cluster (with undo).
- Exports a visual PNG scorecard for Slack, compact text summary, or `.csv` breakdown.

### 2. End-of-Stow Audit & Shift Grade History
- Grades all **87 aisles** (`G` → `A`) across three dimensions:
  - **Clean Aisle?** (`Yes` / `No`) — **20%** weight
  - **Bags Glance** (`Tidy` / `Not Tidy`) — **35%** weight
  - **Bag Zipping** (`Zipped` / `Some` / `Open`) — **45%** weight (`Some` scores **60%**)
- Letter-grade scale applied everywhere: **A** ≥ 90% · **B** ≥ 80% · **C** ≥ 70% · **D** ≥ 60% · **F** < 60%.
- **Shift History & Trends:** Save completed shifts with date, shift label, and notes; view rolling KPIs (Average, Last Trend, Best Shift), historical cluster averages, and an interactive multi-series trend chart (**Overall**, **Clean**, **Tidiness**, **Zipping**, and **90% Goal**).
- Exports shift scorecards as Slack-ready PNG graphics, compact Slack text, per-shift `.csv`, or full historical `.csv`.

### 3. Safe Associate Recognition (Shoutouts)
- Quick-tap behavior chips (plus custom behavior input), floor zone pills, and auto-detected shift phase (`Stow P1`–`P3`, `Pick & Stage`).
- Filterable by **Shift**, **7 Days**, **All**, or **Leaders** (leaderboard), with live search and **Copy Slack**, **Copy WHS**, and `.csv` exports.

### 4. Cold Weather & Rain Jacket PPE Tracker
- Live inventory tracking by jacket type (`Cold Weather` / `Rain`) and size (`S`–`3XL`), including wash/repair counts.
- Fast badge/name autocomplete checkout, repeat-checkout warnings, one-tap returns (`Return (Good)` / `Wash/Dmg`), and **End Shift & Flag** workflow that moves unreturned jackets into persistent **Open Follow-Up Tasks** (`Pending` → `Reminded` → `Escalated to AM/WHS`).

### 5. Associate Directory
- Centralized roster of associate names and logins/badge IDs powering autocomplete across Shoutouts, PPE, and Safety Warnings.
- Automatically captures new associates logged in other tabs, highlights incomplete entries (missing name or login), supports **Import Logs**, **Bulk Import**, and `.csv` export, and provides quick-log shortcuts.

### 6. Safety Warnings (14-Day Rolling Tracker)
- Logs safety infractions with a **14-day rolling active window** and automatic expiration.
- Automatically flags associates with **3+ active warnings** into a prominent **Manager Escalations** section with acknowledgement tracking and one-tap escalation copy.
- Includes a **Top Active Infractions (14-Day Trend)** breakdown for stand-up focus, Slack copy, and `.csv` export.

### Cross-Hub Workflow Tools
- **End-of-Shift Master Handoff:** Compiles Stow, End-of-Stow Audit, Shoutouts, PPE, and Warnings into a single shareable shift handoff report.
- **Sticky Bottom Quick-Dock:** Compact, expandable mobile dock on Stow and Audit tabs for live progress checks, cluster/issue filtering, and `Top ↑` / `Bottom ↓` jumping.
- **Real-Time Cloud Sync + Offline Fallback:** Syncs live via Firebase Firestore with automatic `localStorage` fallback when running offline or unconfigured.
- **Light & Dark Mode:** Class-based theme toggle persisted in `localStorage`.

---

## Cluster Layout

| Cluster | Racks | Aisles | Stow Requirement |
| :--- | :--- | :--- | :--- |
| **G** | 1–32 | 16 | Required |
| **E** | 1–32 | 16 | Required |
| **D** | 1–28 | 14 | Required |
| **C** | 1–28 | 14 | Required |
| **B** | 1–28 | 14 | P2B Optional |
| **A** | 1–26 | 13 | P2B Optional |
| **Total** | — | **87** | **60 Required / 27 Optional** |

---

## Tech Stack & Project Structure

Zero build step required — runs directly in any modern browser over HTTP/HTTPS.

- **Frontend:** Vanilla HTML5, CSS3, ES Modules JavaScript (`app.js`)
- **Styling:** Tailwind CSS (CDN) + `tailwind-config.js` + custom styles & dark mode in `styles.css`
- **Typography:** Inter (Google Fonts)
- **Backend / Sync:** Firebase Firestore v11.0.2 (ES Module CDN) with `localStorage` offline fallback

```text
.
├── README.md            # Project overview, setup, and screenshots
├── docs/screenshots/    # README preview screenshots (offline demo data)
├── index.html           # Single-page hub markup (6 tabs, drawer, modals, bottom dock)
├── app.js               # State management, Firestore sync, grading logic, exports & UI rendering
├── styles.css           # Custom styles, dark mode overrides, and chart/dock styling
├── tailwind-config.js   # Tailwind CDN configuration and early dark-mode bootstrap
├── favicon.svg          # App icon
└── .agents/             # Environment config and agent skills
```

---

## Running Locally

Because `app.js` loads as an ES module (`<script type="module">`), serve the directory with a local static server rather than opening `index.html` via `file://`:

```bash
python3 -m http.server 8000
```

Then open `http://localhost:8000` in your browser.

### Syntax Validation

```bash
node --check app.js && node --check tailwind-config.js
```

---

## Firebase / Firestore Setup

To connect your own Firebase project:

1. Create a Firebase project with **Cloud Firestore** enabled.
2. Replace the `firebaseConfig` object at the top of `app.js` with your project's web app credentials.
3. Ensure your Firestore security rules permit read/write access to the collections used by the hub:
   - `stowTracker/currentShift` — active Stow Cart & Jiffy Bin state
   - `endOfStowAudit/currentShift` — active End-of-Stow Audit state
   - `endOfStowAudit/history` — saved historical shift grades
   - `recognitions` — Shoutout logs
   - `ppeInventory/jackets` — Cold/Rain jacket stock & laundry counts
   - `ppeCheckouts` — active, returned, and follow-up PPE checkouts
   - `associates` — Associate Directory entries
   - `safetyWarnings` — 14-day rolling safety warning records

> **Note:** If `firebaseConfig.apiKey` is left empty or set to `'YOUR_API_KEY'`, the app automatically falls back to browser `localStorage` so it can be tested locally without touching live Firestore data.

---

## Deployment

This repository is configured to deploy automatically via **GitHub Pages** from the `master` branch root (`/`). Merging a PR into `master` updates the live site at [jason-jefferson.github.io/safety-champion-hub](https://jason-jefferson.github.io/safety-champion-hub/).
