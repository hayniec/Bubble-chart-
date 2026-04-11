# Site Communications Bubble Chart

A live bubble chart that tracks whether communications are up or down for each
site. Data is driven by a spreadsheet (CSV) — when the spreadsheet changes,
the chart updates automatically.

The chart is built with pure HTML and CSS — each bubble is a styled `<div>`
(no SVG, no canvas, no libraries). A small vanilla `<script>` block handles
only the CSV loading and polling, because HTML/CSS alone cannot read files.

## How it works

- Each site is a bubble.
- Bubble **color** reflects communication status:
  - **Green** (100) — fully up
  - **Red** (0) — fully down
  - **Yellow** (50) — partially down
  - Any shade in between is a smooth gradient (e.g. 75 = yellow-green).
- Bubble **size** reflects the `Size` column (useful for site
  importance / user count / bandwidth — whatever you want it to mean).

## Running it

This is a static site — no build step required.

```bash
# From the repo root, any static server will work, e.g.:
python3 -m http.server 8000
# then open http://localhost:8000/
```

> A plain static server is required (not `file://`) so the browser can
> fetch `sites.csv` via `fetch()`.

## The spreadsheet

`sites.csv` is the default data source. Columns:

| Column | Meaning                                              |
| ------ | ---------------------------------------------------- |
| Site   | Display name of the site                             |
| Status | 0 – 100. 0 = down (red), 50 = partial (yellow), 100 = up (green) |
| Size   | Relative bubble size (e.g. importance / users)       |

Example:

```csv
Site,Status,Size
HQ - New York,100,80
Data Center West,0,90
Regional Office - Dallas,75,50
```

Edit `sites.csv` in Excel / Google Sheets / any text editor and save.
The chart polls the file every 3 seconds and redraws when it changes.

## Data source options

The page supports three ways to feed the chart:

1. **Default CSV file** — edit `sites.csv` on disk, the chart reloads it
   automatically every 3 seconds.
2. **Upload a CSV** — use the "Load CSV" picker. Re-saving the same file
   on disk will be picked up on the next poll.
3. **Google Sheets (published CSV URL)** — in Google Sheets, choose
   *File → Share → Publish to web → CSV*, copy the URL, and paste it into
   the "Google Sheets published CSV URL" box. The chart will poll it
   every 3 seconds, so edits in Google Sheets flow through automatically.

## Status labels

The label under each site name is derived from the Status number:

| Status range | Label        |
| ------------ | ------------ |
| ≥ 95         | UP           |
| 61 – 94      | MOSTLY UP    |
| 40 – 60      | PARTIAL      |
| 6  – 39      | MOSTLY DOWN  |
| ≤ 5          | DOWN         |

The color gradient is continuous regardless of the label.
