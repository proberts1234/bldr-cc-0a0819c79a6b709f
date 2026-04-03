# Park's Command Center

A clean, dark-theme personal dashboard — single-page HTML app, zero dependencies.

## Stack

- Pure HTML / CSS / JavaScript
- No frameworks, no build step, no external dependencies
- Reads all content from `data.json` at runtime via `fetch()`

## Files

| File | Purpose |
|------|---------|
| `index.html` | The entire dashboard app |
| `data.json` | All content — edit this to update the dashboard |

## Updating Content

Edit `data.json` only. The dashboard reads it on every page load, so changes are live immediately.

Key fields:

- `anchoring` — the large italicized words at the top
- `lastUpdated` — ISO date string (YYYY-MM-DD)
- `businessProjects` — status options: `live`, `in-progress`, `waiting`, `planned`, `active`, `on-hold`, `ongoing`
- `websiteAudit.done` / `.open` — audit checklist (done list is collapsible)
- `personalProjects` — status options: `todo`, `upcoming`
- `metrics` — stat boxes in the right column
- `upcomingDates` — timeline; items within 2 days get a "Soon" badge
- `recentWins` — reverse chronological win log
- `quickLinks` — keys map to labeled buttons

## Running Locally

Open `index.html` in a browser. Because the page fetches `data.json`, you'll need a local server if your browser blocks file-based fetch:

```bash
python3 -m http.server 8080
# then open http://localhost:8080
```

## Deployment

Push to any static host (GitHub Pages, Netlify, Vercel). No build step required.
