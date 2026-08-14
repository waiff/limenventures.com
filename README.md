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

## Contact obfuscation

The phone number and email address are deliberately **not** written in plain text anywhere in `index.html`, and the footer links ship without an `href`. Do not "fix" this by pasting the real values back in.

Three layers do the work:

1. **The rendered markup is broken on purpose.** The number is interrupted by `<i class="decoy">` spans that CSS hides, and the email's `@` and `.` exist only as CSS `::before` content. A harvester regexing the raw HTML finds no address and a wrong number, while a human — even with JavaScript disabled — sees both correctly.
2. **The real values are base64 of the reversed string**, held in `data-v`. Obscurity, not encryption; it just defeats grep.
3. **The link is assembled only on human intent** — the first `pointerenter`, `focus`, `touchstart`, or activation. A scraper that merely loads the page, headless browser included, dumps a DOM with `href="null"` and the masked text. On that first interaction the real `href` and clean, copy-friendly text are swapped in.

To change either value, regenerate the payload rather than editing the mask by hand:

```
node -e 'console.log(Buffer.from([...process.argv[1]].reverse().join("")).toString("base64"))' 'you@example.com'
```

Then update `data-v` and redraw the visible mask to match.

This stops bulk address harvesters, which is the realistic threat. It cannot stop a determined scraper that drives a real browser and synthesizes interaction — nothing client-side can, since the address has to reach the user eventually. Keyboard access, screen readers, and copy/paste all still work.
