# Seat Monster

<img src="seat-monster-logo.jpg" alt="Seat Monster logo" width="220">

A printable, one-page classroom seating chart with student cards, paper daily-tracking boxes and an assignment log.

- **One file:** everything is in `index.html` (plain HTML, CSS and JavaScript). No build step, no frameworks.
- **Private by design:** the page makes no network requests and loads no outside fonts, icons or scripts. Student information is saved only in the teacher's own browser (`localStorage`, key `seating_chart_v1`) and in backup files the teacher chooses to download (for moving to another computer).
- **Works offline:** download `index.html` and double-click it, or use the GitHub Pages site.

## Using it
1. Open the page. A sample class of fictional students is shown; click **Remove the sample students** in the Get started panel to start fresh.
2. Click **Import class list…** (or drag a file onto the page): Jupiter-style seating chart PDFs (one class per page, several classes at once), Excel (.xlsx), Word (.docx), CSV or text. Seating layouts are seated automatically; IEP / 504 / ENL columns or notes become tags. Or click **Type or paste names…** and paste one student per line. **Auto-arrange…** seats everyone A–Z, by group, IEP/504/ENL up front, or at random.
3. Drag students between desks (or click one, choose **Move**, then click a desk), click a desk to edit it, or set desks to **Assignment log**. Drag the front-of-room banner to any wall, and use **Room layout → Add a door** for each door (drag doors along the walls). **Undo** (Ctrl/Cmd+Z) reverses the last change.
4. Click **Print / Save as PDF**. Each chart fits on one page (US Letter). Choose **This class** or **All classes** (one PDF, one page per class), and **Teacher copy** or **Substitute copy**. The substitute copy prints names only: no IEP / 504 / ENL or other tags, no reading / math levels, no seating rules and no hidden chart data, plus an optional notes box.

**Seating rules:** click a student to mark "Needs a front-row seat" or "Keep apart from" a classmate. Rules are never printed. **Auto-arrange** follows them, and can also give everyone new neighbors. **Saved seatings** keeps earlier arrangements (Auto-arrange saves the old one first) so you can go back to one.

## Rebuilding a chart from a printed PDF
Every printed page carries an invisible copy of what is on the chart (heading, layout, seats and only the card fields that are switched on), as 1px white text plus a tiny `seatmonster:` link. **Import class list…** recognizes these PDFs and reads them back inside the browser; the PDF is never uploaded. Unplaced students are not printed, so they are not in the PDF.

## Logo
The sidebar and browser-tab icon use a small crop of the Seat Monster logo, embedded inside `index.html` (`const LOGO_SRC`) so the single file still works offline. To swap it, set `LOGO_SRC` to another image file name in the same folder, or to a `data:` URL.

---
Seat Monster · a Textual Healing product · © J Lederer 2026. Seat Monster is an original invention of J Lederer.
