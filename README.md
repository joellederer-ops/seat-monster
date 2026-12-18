# Seat Monster

<img src="seat-monster-logo.jpg" alt="Seat Monster logo" width="220">

A printable, one-page classroom seating chart with student cards, paper daily-tracking boxes and an assignment log.

- **One file:** everything is in `index.html` (plain HTML, CSS and JavaScript). No build step, no frameworks.
- **Private by design:** the page makes no network requests and loads no outside fonts, icons or scripts. Student information is saved only in the teacher's own browser (`localStorage`, key `seating_chart_v1`) and in backup files the teacher chooses to download (for moving to another computer).
- **Works offline:** download `index.html` and double-click it, or use the GitHub Pages site.

## Using it
1. Open the page. A sample class of fictional students is shown; click **Clear Roster** to start fresh.
2. Click **Import class list…** (or drag a file onto the page): Jupiter-style seating chart PDFs (one class per page, several classes at once), Excel (.xlsx), Word (.docx), CSV or text. Seating layouts are seated automatically; IEP / 504 / ENL columns or notes become tags. Or click **Paste roster…** and paste one student per line.
3. Drag students between desks, click a desk to edit it, or set desks to **LOG** for the assignment log.
4. Click **Print / Save as PDF**. The chart always fits on one page (US Letter).

## Rebuilding a chart from a printed PDF
Every printed page carries an invisible copy of what is on the chart (heading, layout, seats and only the card fields that are switched on), as 1px white text plus a tiny `seatmonster:` link. **Backup files → Start from a printed PDF** reads it back inside the browser; the PDF is never uploaded. Unplaced students are not printed, so they are not in the PDF.

## Logo
The sidebar and browser-tab icon use a small crop of the Seat Monster logo, embedded inside `index.html` (`const LOGO_SRC`) so the single file still works offline. To swap it, set `LOGO_SRC` to another image file name in the same folder, or to a `data:` URL.

---
Seat Monster · a Textual Healing product · © J Lederer 2026. Seat Monster is an original invention of J Lederer.
