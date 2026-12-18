# Seat Monster

A printable, one-page classroom seating chart with student cards, paper daily-tracking boxes and an assignment log.

- **One file:** everything is in `index.html` (plain HTML, CSS and JavaScript). No build step, no frameworks.
- **Private by design:** the page makes no network requests and loads no outside fonts, icons or scripts. Student information is saved only in the teacher's own browser (`localStorage`, key `seating_chart_v1`) and in backup files the teacher chooses to save.
- **Works offline:** download `index.html` and double-click it, or use the GitHub Pages site.

## Using it
1. Open the page. A sample class of fictional students is shown; click **Clear Roster** to start fresh.
2. Click **Paste roster…** and paste one student per line (`Maya Lin, Grp 1, IEP ENL, Rdg: 78`).
3. Drag students between desks, click a desk to edit it, or set desks to **LOG** for the assignment log.
4. Click **Print / Save as PDF**. The chart always fits on one page (US Letter).

## Adding your own logo
Put a square image (for example `logo.png`) next to `index.html`, then set `const LOGO_SRC = 'logo.png';` near the top of the script in `index.html`.
