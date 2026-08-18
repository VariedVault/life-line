# Life Line

Your life, drawn as a subway map. Add the stops — born, moved, graduated, first job,
whatever mattered — and Life Line lays them out on a vertical rail, spaced by real
time, so you can scroll or "ride the line" from your first stop to today.

**Live demo:** https://variedvault.github.io/life-line/

It's a single HTML file. No build step, no framework, no backend, no account.
Everything you enter stays in your browser.

## Features

- Time-proportional rail — a six-year gap is drawn six times as tall as a one-year gap
- Ride the line: an animated camera pass through every stop, oldest to newest
- Zoom and scrub the timeline by hand
- A live "today" marker with your current age, plus a dashed "still going" segment
  if today is past your last stop
- Share a read-only link to your line (`#d=...` in the URL — nothing leaves your browser)
- Export your line as JSON, SVG, or PNG; import it back in later
- Keyboard support: arrow keys jump stop-to-stop, all controls are focusable
- Respects `prefers-reduced-motion` (jumps between stops instead of animating)

## Build your own

Life Line is a GitHub template repo, so you can spin up your own copy without
forking history:

1. Click **Use this template** on the [GitHub repo](https://github.com/VariedVault/life-line)
   (or fork it, that works too).
2. Turn on GitHub Pages for your copy: **Settings → Pages → Deploy from a branch →
   `main` / `/ (root)`**.
3. Open your new `https://<you>.github.io/<repo>/` URL and start adding stops.

Or just download `index.html` and open it directly in a browser — it works fully
offline, no server required.

## Data format

Every event is normalized to this shape internally, and this is what
`life-line.example.json` and "Export JSON" produce:

```json
{
  "id": "a-generated-id",
  "year": 1994,
  "month": null,
  "title": "Born",
  "place": "Columbus, OH",
  "description": "The line begins.",
  "category": "milestone"
}
```

- `year` — required, integer
- `month` — `1`–`12`, or `null` if you only know the year
- `title` — required, short label shown on the rail
- `place` — optional, shown inline next to the date (e.g. for travel stops)
- `description` — optional, a line or two, wraps under the title
- `category` — one of `milestone`, `work`, `education`, `travel`, `personal`

"Import JSON" accepts a plain array of objects like the one above (extra/missing
fields are tolerated and normalized on load).

## Customizing

Everything below lives in the `<style>` and `<script>` blocks at the top of
`index.html` — no build step, just edit and refresh.

| What | Where |
|---|---|
| Category colors & labels | `CATEGORIES` object near the top of the `<script>` block |
| Dark theme colors (bg, panel, rail, text) | CSS custom properties in `:root` |
| Sample/demo life | `SAMPLE_EVENTS` array in the `<script>` block (also mirrored in `life-line.example.json`) |
| Rail spacing, lane widths, ride speed | `PAD_TOP`, `PAD_BOTTOM`, `LANE_STEMS`, `SPEED_MS` constants |
| Fonts | the Google Fonts `<link>` in `<head>` (Archivo / IBM Plex Mono / Public Sans) |

## Privacy

Life Line has no backend and no analytics. Your events are stored only in your
browser's `localStorage`, under the key `life-line:events:v1`. Nothing is sent
anywhere unless you explicitly click "Copy share link" (which encodes your data
into a URL you choose who to send) or one of the export buttons (which saves a
file to your own device).

## License

MIT — see [LICENSE](./LICENSE). Copyright (c) 2026 Balaji Jayakumar.
