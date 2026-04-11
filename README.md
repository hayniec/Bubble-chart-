# Site Communications Bubble Chart — SharePoint Edition

A bubble chart that tracks whether communications are up or down for each
site, driven by a **SharePoint list** instead of a CSV file. Click the
**Refresh** button in the header to pull the latest list items.

The chart is built with pure HTML and CSS — each bubble is a styled `<div>`
(no SVG, no canvas, no libraries). A small vanilla `<script>` block handles
only the SharePoint REST call and the DOM build.

## How it works

- Each row in the SharePoint list becomes a bubble.
- Bubble **color** reflects communication status on a smooth red → yellow →
  green gradient:
  - **Green** (100) — fully up
  - **Red** (0) — fully down
  - **Yellow** (50) — partially down
  - Any number in between produces the appropriate in-between shade.
- Bubble **size** scales from the `Size` column.
- Refresh is fully **manual** — nothing polls in the background.

## Required SharePoint list schema

Create a SharePoint list with these columns (internal names must match):

| Column   | Type            | Meaning                                                |
| -------- | --------------- | ------------------------------------------------------ |
| `Title`  | Single line text | Display name of the site (the built-in Title column)  |
| `Status` | Number (0–100)  | 0 = down (red), 50 = partial (yellow), 100 = up (green) |
| `Size`   | Number          | Relative bubble size (e.g. importance / users)         |

Example items:

| Title              | Status | Size |
| ------------------ | ------ | ---- |
| HQ - New York      | 100    | 80   |
| Data Center West   | 0      | 90   |
| Regional - Dallas  | 75     | 50   |
| Warehouse - Chicago | 50    | 40   |

## Usage

1. Open `index.html` (hosted in SharePoint — see below).
2. Enter your **Site URL** (e.g. `https://contoso.sharepoint.com/sites/ops`).
   Leave it blank to use the current SharePoint site (if the page is
   embedded in SharePoint).
3. Enter your **List** name (the display name, e.g. `Comms Status`).
4. Click **Refresh**.

The site URL and list name are remembered in `localStorage`, so the page
will auto-load the same list the next time you open it.

## Hosting options

### Recommended: inside SharePoint (no auth setup needed)

1. Upload `index.html` and `styles.css` to a document library on your
   SharePoint site (for example *Site Assets*).
2. On a SharePoint page, add an **Embed** web part (or classic *Page Viewer*)
   and point it at the URL of `index.html` in Site Assets.
3. When the user views the page, the browser sends their SharePoint
   session cookies with every request (`credentials: "include"`), so the
   REST call is authenticated automatically.
4. Make sure the viewing user has at least **Read** permission on the list.

### External hosting

If you serve `index.html` from outside SharePoint (e.g. GitHub Pages,
your own web server), cookie-based auth won't work. You will need to:

- Register an Azure AD app with `Sites.Read.All` (delegated) permission.
- Use MSAL.js to acquire an access token.
- Add `"Authorization": "Bearer " + token` to the `fetch` headers in
  `index.html` inside `fetchSharePointList()`.

Also, the SharePoint tenant must allow CORS from your hosting origin,
which typically requires an admin-configured SPFx context or a proxy.
For most people, embedding the page inside SharePoint is much simpler.

## Files

- `index.html` — markup + SharePoint REST loader
- `styles.css` — all visual styling (bubbles, gradient, layout, header)
- `README.md` — this file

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
