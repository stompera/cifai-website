# cifai-website

Quarto version of the CIFAI (Civic Financial Analysis with AI) website.

## Structure

- `index.qmd`: page content
- `styles.css`: site styles (Quarto runs in `minimal` mode, so no Bootstrap)
- `_includes/`: fixed navigation header and extra `<head>` tags
- `assets/`: PT Serif and PT Mono fonts (SIL OFL 1.1, see `assets/fonts/OFL.txt`) and cover image
- `_design/`: design guide (`DESIGN.md`) and how the project repos follow it (`project-repos.md`); not published

## Preview locally

```bash
quarto preview
```

## Deploy

Pushing to `main` runs `.github/workflows/publish.yml`, which renders the site and deploys `_site/` to GitHub Pages.
In the repository settings, set **Pages → Build and deployment → Source** to **GitHub Actions**.

## License

Copyright (c) 2026 Alex Stomper. All rights reserved, except for material used under its own license (the CC BY 4.0 sources of the SovMoS wiki and the PT Serif and PT Mono fonts). See `LICENSE`.
