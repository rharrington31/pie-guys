# Pie Guys

Quarto analysis of Guys & Pies "World's Best Pie" voting, in R with interactive plotly charts.

- `pie-guys-analysis.qmd` is the source. It reads both Google Sheets live on every render and never writes to them.
- `pie-guys-analysis.html` is the rendered, self-contained report (open it in any browser).

## Render

```bash
quarto render pie-guys-analysis.qmd
```

Needs R packages `tidyverse`, `googlesheets4`, `plotly`, `DT`, `broom`, `janitor` and `glue`. The sheets are link-shared, so no login is needed; if that changes, the first render opens a browser for your Google login.

## After each meeting

Add any new savory pies to `savory_pies` in section 7 (anything not listed counts as sweet). Everything else updates itself, including new "Meeting N" ballot tabs.

## Branding

- `brand.scss`: Guys & Pies theme (cream background, navy text, brick accents; Fraunces headings, Libre Franklin body, Ultra for the masthead kicker). Fonts load from Google Fonts at render time.
- `_masthead.html`: the seal above the title.
- `assets/`: seal and lockup files (SVG and PNG).
- Chart colours live in `pal` at the top of the QMD; `brand_plotly()` applies the fonts and background to every plotly chart automatically.

## Publishing

The report is live at <https://rharrington31.github.io/pie-guys/> (GitHub Pages, served from `main`). To update it, re-render and push:

```bash
quarto render pie-guys-analysis.qmd && git add -A && git commit -m "Update report" && git push
```
