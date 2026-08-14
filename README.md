# limenventures.com

A single-page directory for Limen Ventures, linking out to each of the group's projects. It is one static `index.html` with no build step, no dependencies, and no external network requests — inline styles, inline SVG icons, system fonts, and ~30 lines of JS for the EN/CS language toggle. English renders without JavaScript; the toggle is progressive enhancement and remembers the choice in `localStorage`.

## Local preview

```
python3 -m http.server 8000
```

Then open http://localhost:8000.

## Deploy

Serve the repository root as a static site — GitHub Pages, Vercel, Netlify, or any web host — and point `limenventures.com` at it. There is nothing to install or compile.

## Editing content

Projects are the four `.tile` blocks in `index.html`. A project with a live site is an `<a class="tile">` with an arrow and its domain in the footer; one without is a `<div class="tile is-quiet">` showing a "Site in progress" badge. To publish a project, swap the `<div>` for an `<a href="…" target="_blank" rel="noopener noreferrer">`, replace the badge with `<span class="tile-domain">`, and add the arrow markup copied from a linked tile.

Translations live on the elements themselves as `data-en` / `data-cs` attributes — keep both in sync when copy changes.
