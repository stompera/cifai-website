# CIFAI website design guide

How the CIFAI website looks, and how to build a page that fits it. Everything
here is already in `styles.css`: a page that uses the classes below gets the
design for free. Write new CSS only for what the page itself needs.

(This folder starts with `_`, so Quarto does not publish it.)

## Fonts

| Role | Font | Weights |
|---|---|---|
| Headings, text, the CIFAI wordmark | **PT Serif** | 400, 700, both with italics |
| Navigation, section labels, buttons, citations, figures in tables | **PT Mono** | 400 (700 is drawn by the browser) |

- Both fonts are served from `assets/fonts/` (SIL Open Font License, see
  `assets/fonts/OFL.txt`). Never link Google Fonts or any other font service:
  that sends visitors' IP addresses to a third party.
- Use only weights 400 and 700. PT Serif has no 500 or 600.
- In CSS: `font-family` is set on `:root`; for the mono font use
  `font-family: var(--mono-font);`.
- Letter-spacing: at most a little negative on large headings (-.02em to
  -.03em), none on text.

## Colours

All on a dark background; take colours from the variables, not new hex codes.

| Variable | Value | Use |
|---|---|---|
| `--gradient` | `#030205` → `#140b23` → `#512582` | page and navigation background |
| `--heading` | `#fff` | headings, labels |
| `--text` | `#e4dfea` | reading text |
| `--rule` | lavender at 25% | thin dividers, button borders |
| lavender `#cdb8f5` | | accents, links that need colour, citations (`--source` in the wiki, `--accent` in the dashboard) |

Status colours, in the SovMoS dashboard only: safe `#2fbd74`, fragile
`#f2a53b`, distressed `#f0656a`. Do not use green, amber or red for anything
else, so they keep their meaning.

## Type scale

| Element | Class | Desktop (1440 px) | Phone (375 px) |
|---|---|---|---|
| Cover initials ("CIFAI", "SovMoS") | `.initials` | 176 px, bold | 106 px |
| Cover full name | `.fullname` | 59 px | 36 px |
| Section heading | `h2` in `.project` / `.method` | 56 px, bold | 40 px |
| Lead paragraph | `.lead` | 38 px | 26 px |
| Section label ("About", "Workflows") | `.about` | 22 px, mono bold | 18 px |
| Reading text | `.reading` | 19 px | 17 px |
| Navigation, buttons | | 14 px, mono | 14 px |

Each step is 1.3 to 3 times the one below. Keep new elements on these steps
rather than adding sizes in between.

## Building blocks

In Quarto markdown (see `index.qmd`, `sovmos/index.qmd` and `filaby.qmd`):

**Cover** — initials, full name, the project's logo strip, and pill links:

```markdown
::: {.cover role="region" aria-label="SovMoS cover"}
::: {.wrap .cover-inner}
::: cover-grid
# [SovMoS]{.initials} [**Sovereign Margin`<br>`{=html} of Safety**.]{.fullname}

![](../assets/images/mobius_SovMoS.png){.sculpture width="1200" height="1046" fig-alt="Möbius strip made of letters, with SOVMOS on its front bend"}
:::

::: cover-foot
::: cover-actions
[Open the dashboard](dashboard/index.html){.back-link}
[Back to home](../index.qmd){.back-link}
:::
:::
:::
:::
```

**Section with a label** — a mono label above the heading, reading text, a
"learn more" pill:

```markdown
## [About]{.about} SovMoS. {#sovmos-title}

::: reading
Text …
:::

[Learn more about SovMoS](sovmos/index.qmd){.read-more}
```

- `.wrap` keeps content in the page column (max 90rem, with side gutters).
- `.back-link` is the large pill (cover links), `.read-more` the small one.
- Headings end with a full stop ("SovMoS.", "With AI."), as on the home page.

## Logo strips

Each project has a Möbius strip of letters with its name on the front bend,
drawn by the Mathematica notebook `cifai/logo/matrix_mobius_PT.nb` (in the
CIFAI Seafile folder, not in this repo):

| Project | Image | Settings |
|---|---|---|
| CIFAI | `assets/images/mobius_CIFAI.png` | `mobius_CIFAI_settings.wl` |
| SovMoS | `assets/images/mobius_SovMoS.png` | `mobius_SovMoS_settings.wl` |
| FiLaby | `assets/images/mobius_FILABY.png` | `mobius_FILABY_settings.wl` |

- The notebook's "Save PNG (current view)" button writes the image straight
  into this repo: margin cropped, 1200 px wide, in the site's lavender. The
  settings file records every choice, so the strip can be drawn again:
  `logoGraphic["…_settings.wl"]` in the notebook.
- The image has a black background on purpose: the `.sculpture` class blends
  it onto the gradient (`mix-blend-mode: screen`). Do not make it
  transparent and do not put it on a light background.
- After a new save, update the image's `width` and `height` in the page to
  the new file's size.
- File names are case-sensitive on the server: `mobius_SovMoS.png`, not
  `mobius_SOVMOS.png`.

## Pages exported from the project repos

The SovMoS wiki (`sovmos/wiki/`) and dashboard (`sovmos/dashboard/`) are
copied in from the SovMoS repo; a FiLaby wiki or dashboard would come from
the FiLaby repo the same way. They load this site's `styles.css` and add their
own styles on top. Change their styles in the project repo, never only here:
the next export overwrites the copies. See `_design/project-repos.md`.

## Checklist for a new or changed page

- [ ] Uses the classes above; no new fonts, sizes or colours.
- [ ] Text in PT Serif, labels and buttons in PT Mono, weights 400 / 700 only.
- [ ] No external fonts, scripts or images (everything served from this site).
- [ ] Images have alt text (`fig-alt`), and `width` / `height` match the file.
- [ ] Checked on a phone-sized window as well as on desktop:
      `quarto preview` and resize the browser.
