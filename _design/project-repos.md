# Bringing the new design into the project repos

The website switched from Space Grotesk to PT Serif and PT Mono, with a new
type scale (see `DESIGN.md`). Pages that a project repo exports into the
website must follow, or the next export brings back the old font, which the
website no longer serves (the text would fall back to a system font).

This applies to the SovMoS repo now, and to the FiLaby repo as soon as it
exports pages (a wiki, a dashboard) into the website.

## What changes

The same rules for every exported page:

1. **Fonts**: `font-family: "PT Serif", Georgia, serif` for text and
   headings; `var(--mono-font)` (PT Mono, defined in the website's
   `styles.css`) for labels, breadcrumbs, buttons and citations. Remove every
   mention of Space Grotesk and its `SpaceGrotesk.woff2` preload; preload
   `assets/fonts/PTSerif-400-latin.woff2` instead.
2. **Weights**: only 400 and 700. Change `font-weight: 500` to 400 and
   `font-weight: 600` to 700.
3. **Letter-spacing**: the large negative values (-.05em to -.087em) were made
   for Space Grotesk. Use -.02em on large headings, -.01em on small ones,
   nothing on labels and text.
4. **Form controls**: `button, input, select { font-family: inherit }`, or
   buttons keep the system font.
5. **Load the website's stylesheet** (`<link rel="stylesheet"
   href="../../styles.css">` or the equivalent relative path) rather than
   copying its rules: then the next design change reaches the page by itself.

## SovMoS repo: the exact change

`project-repos.patch` (in this folder) holds the change to the two files the
SovMoS repo exports:

| On the website | In the SovMoS repo |
|---|---|
| `sovmos/wiki/wiki.css` | the stylesheet `scripts/export-quarto.py` copies |
| `sovmos/dashboard/index.html` | the page `dashboard/publish.py` copies |

The simplest way: copy the two files from the website repo over their
originals in the SovMoS repo. The export copies them verbatim, so the
originals match the website's old copies. If an original has changed since
the last export, apply the patch instead. From the SovMoS repo's root, with
`WIKI` and `DASH` set to the folders that hold the two originals:

```bash
git apply --check -p3 --directory="$WIKI" --include="$WIKI/wiki.css" path/to/project-repos.patch
git apply --check -p3 --directory="$DASH" --include="$DASH/index.html" path/to/project-repos.patch
```

`--check` only tests; drop it to apply. Then export again and check the
wiki and the dashboard in `quarto preview` of the website.

## FiLaby repo

One patch cannot cover both repos: a patch names exact files and lines, and
the FiLaby repo has none of these files yet. What carries over:

- If FiLaby reuses the SovMoS export setup (a `wiki.css` built on the
  website's `styles.css`, a dashboard page that links it), start from the
  website's current `sovmos/wiki/wiki.css` and `sovmos/dashboard/index.html`:
  they already follow the new design. The patch then is not needed.
- Otherwise, apply the five rules above to whatever FiLaby exports, and
  follow `DESIGN.md` for sizes, colours and building blocks.

The FiLaby landing page itself (`filaby.qmd`) lives in the website repo and
already uses the new design; only its cover image is still the old knot. The
FiLaby logo strip is ready: `assets/images/mobius_FILABY.png` (see
"Building blocks" in `DESIGN.md` for the cover markup).
