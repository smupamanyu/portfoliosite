# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Running

Static HTML/CSS/JS with no package manager, build step, linter or tests. To preview:

```
python -m http.server 8000
```

Then open `http://localhost:8000/`. Verify changes visually in a browser. The only external services are Google Fonts, YouTube embeds/thumbnails and Formspree (the contact form in `index.html`, which sends a real message when submitted).

## Rebuilding resume.pdf

`index.html` offers `resume.pdf` as a download. It is rendered from `resume.html`, so rebuild it after any change there (PowerShell, from the project root, needs network for the fonts):

```powershell
& "C:\Program Files (x86)\Microsoft\Edge\Application\msedge.exe" --headless=new --user-data-dir="$env:TEMP\edge-pdf" --virtual-time-budget=15000 --no-pdf-header-footer --print-to-pdf="$PWD\resume.pdf" "$(([uri]"$PWD\resume.html").AbsoluteUri)"
```

The file is written a few seconds after the command returns. Check that it is still one page.

## Documents

Each HTML file is self-contained, with its own inline CSS (and JS). Nothing is shared between them.

- `index.html`: the portfolio site.
- `resume.html`: one-page resume with its own `@media print` rules and a Print/PDF button. It links back to `index.html`; `index.html` links only to the rendered `resume.pdf`. Its sidebar tools and condensed entry text are written by hand.
- `portfolio-print.html`: A4 print edition of the portfolio.
- `creatiwise/` (gitignored): a separate brand, unrelated to the portfolio, with a different palette and type. `Creatiwise Brand Guidelines.html` is a 1920×1080 slide deck that loads `deck-stage.js`, which is not in the folder. `Creatiwise Brand Guide - Print.html` is the A4 landscape version.

## Content is duplicated across the portfolio documents

In `index.html`, work items come from the `PROJECTS`, `TRACKS` and `VIDEOS` arrays in the script block. `portfolio-print.html` repeats the same text verbatim as static markup, and `resume.html` repeats the bio, tools and contact details. A content change in one usually needs to be made in the others. The palette and font variables in `:root` are also copied into each of the three files.

## How `index.html` fits together

- `renderProjects()`, `renderTracks()` and `renderVideos()` build the cards with `innerHTML` template strings, so array values are interpolated unescaped. The project modal reads the same `PROJECTS` object but uses `textContent`, so HTML entities and tags work on cards and show literally in the modal.
- Scroll animation relies on the `.reveal` class. The `IntersectionObserver` is attached once, after the render calls, so elements added later stay invisible unless observed. Stagger classes exist only for `reveal-d1` to `reveal-d4`.
- The native cursor is hidden (`cursor: none`) and replaced by `.cursor-dot`/`.cursor-ring`. A new clickable element needs `cursor: none`, and must match `HOVER_SEL` to get the hover state. Touch devices restore the native cursor on `body`.
- The desktop nav (`.nav-links`) and mobile menu (`.nav-overlay`) are separate lists, so a nav change needs both.
- The hero canvas draws particles sampled from the words in `WORDS`, with its own hard-coded ink colour and font.

## Asset paths

Project art is in `assets/designs/`, track covers in `assets/artworks/`. `assets/covers/` is not referenced by `index.html`.

The pages use the JPEG track covers; the PNGs beside them are the originals.

Asset filenames are mixed-case (`WestGateCover.jpg`). Match the case exactly: Windows ignores a mismatch, but a case-sensitive host does not.
