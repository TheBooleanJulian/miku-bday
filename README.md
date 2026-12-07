<p align="center"><img src=".github/assets/hero.png" alt="MIKU.39 Birthday: A sci-fi futuristic countdown landing page for Hatsune Miku's 19th birthday celebration, with an auto-unlocking schedule and leaderboard management system" width="100%"></p>

<div align="center">

# MIKU.39 — Birthday Countdown & Event Page

**A sci-fi futuristic countdown landing page for Hatsune Miku's 19th birthday celebration, with an auto-unlocking schedule and live leaderboard.**

![HTML](https://img.shields.io/badge/-HTML-E34F26?logo=html5&logoColor=white)
![License](https://img.shields.io/badge/license-AGPLv3%20%2B%20Commercial-00D4C8.svg)

</div>

---

## What it does

A self-contained static event site for Hatsune Miku's 39/19th birthday celebration. The landing page (`index.html`) shows a synthesizer-styled countdown to the event; at countdown-zero (or after the event start) it unlocks a hidden schedule/leaderboard page (`schedule.html`) with the event timeline, game links, and live Mikudollars leaderboards pulled from a Google Sheet. A password-gated admin dashboard (`admin.html`), reachable only through a hidden easter egg on the landing page, lets the organiser manage games and write scores straight to the live sheet.

## Features

- **Sci-fi countdown** — real-time countdown timer to the event date/time, with interactive draggable synth knobs and a live SYNC meter
- **Auto-unlocking schedule** — `schedule.html` unlocks automatically at countdown-zero (or via a `?unlocked=true` URL param for testing)
- **Live leaderboard** — backed by a real Google Sheet via a Google Apps Script Web App; `schedule.html` polls it every ~20s with no redeploy needed for new scores
- **Password-gated admin dashboard** — hidden behind an in-page easter egg (max out the FILTER knobs), lets the organiser add/edit/delete games and write player scores directly to the Sheet
- **Data export** — export games and leaderboard data as JSON from the admin dashboard
- **Mobile-first responsive layout** — countdown and title reorder to the top on phones; desktop keeps the full multi-panel dashboard
- **No build tools or external libraries** — pure HTML/CSS/JavaScript, deployable as a static site

## Tech Stack

| Layer | Choice |
|---|---|
| Frontend | Static HTML/CSS/JavaScript (no build step) |
| Leaderboard backend | Google Sheets + Google Apps Script Web App |
| Local persistence | Browser `localStorage` (admin game links) |
| Hosting | Zeabur (static site) |

## Screenshots

_Screenshots coming soon — the `assets/` folder currently holds design/moodboard art rather than page captures of the live site._

## Quick Start

This is a static site — no build step required.

```bash
git clone https://github.com/TheBooleanJulian/miku-bday
cd miku-bday
python -m http.server 8000
# open http://localhost:8000
```

To deploy on Zeabur, push to GitHub, import the repo, and deploy as a static site.

### Live leaderboard setup

The leaderboard is backed by a real Google Sheet, read/written through a small Google Apps Script Web App — see [`admin-api/README.md`](admin-api/README.md) for the one-time deployment steps. Until that URL is set as `APPS_SCRIPT_URL` in both `schedule.html` and `admin.html`, the leaderboard panels show "unavailable" — everything else on the site works without it.

## Project Structure

```
miku-bday/
├── index.html          # Main countdown landing page (self-contained: inline CSS/JS)
├── schedule.html       # Hidden schedule/leaderboard (auto-unlocks at event time)
├── admin.html          # Password-gated admin dashboard for managing games & scores
├── admin-api/          # Google Apps Script + setup guide backing the live leaderboard
├── style.css           # Shared styling for schedule.html & admin.html
├── script.js           # Legacy countdown logic (not used by index.html)
└── assets/             # Design assets (avatar, moodboards, textures)
```

## Status / Roadmap

- [x] Sci-fi countdown landing page with interactive synth knobs
- [x] Auto-unlocking schedule page
- [x] Live Google Sheets–backed leaderboard
- [x] Password-gated admin dashboard with game management and score entry
- [x] JSON data export
- [ ] Detect cancelled/removed games automatically reflected on the schedule page
- [ ] Optional multi-event reuse (currently hardcoded to one event date)

## Changelog

- **2026-09-15** — Fixed a crash in the "Enter the Simulation" button and switched the timer to count up after the event
- **2026-08-30** — Unlocked the simulation button behind the running countdown; added pinned Miku Quiz link to the games screen
- **2026-08-28** — Wired up the live Google Sheets leaderboard and gated the admin dashboard; added interactive synth knobs, live sync bar, and the simulation-access easter egg; added Data Archive poster lightbox
- **2026-08-27** — Iterated on the scrolling grid-texture background layer
- **2026-08-26** — Initial commit: Miku birthday countdown & event site, later rebuilt as a synthesizer control-room interface

<!-- tbj:license:start · managed by tbj-brand — edits inside are overwritten -->
## License

This project is dual licensed.

- **Community Edition** — [GNU Affero General Public License v3 (AGPLv3)](LICENSE). Free to use, modify, and self-host. If you distribute a modified version or run it as a network service, you must make the corresponding source available.
- **Commercial License** — for organisations that want to embed, modify, or distribute this software without AGPLv3's obligations. See [COMMERCIAL-LICENSE.md](COMMERCIAL-LICENSE.md).
<!-- tbj:license:end -->

---

<div align="center">
<sub>Built by <a href="https://github.com/TheBooleanJulian">@TheBooleanJulian</a></sub>
</div>
