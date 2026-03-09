# Nexer Quarto RevealJS Template

A public Quarto RevealJS template for Nexer presentations, built as a reusable format extension rather than a one-off slide deck.

It gives you a branded starting point with:

- a reusable RevealJS format under `_extensions/nexer`
- a custom SCSS theme compiled through Quarto's theme pipeline
- a custom title-slide partial for a stronger opening frame
- bundled Nexer logo assets for portability
- a starter deck in `template.qmd`

## Preview

### Title slide

![Title slide preview](assets/screenshots/title-slide.png)

### System slide

![System slide preview](assets/screenshots/system-slide.png)

### Image-led slide

![Image-led slide preview](assets/screenshots/image-slide.png)

## Design direction

The template translates Nexer's brand direction into a practical RevealJS system:

- black and white as the primary visual base
- restrained use of Nexer accent colors for emphasis
- uppercase display typography for major narrative moments
- image use as an exception, not the default state
- layouts that hold up in both live presentation and exported HTML/PDF

## Fonts

The official Nexer brand fonts are proprietary, so this public template uses free approximations:

- `Cabinet Grotesk` for display and headline use
- `General Sans` for body, metadata, and UI text

These are exposed as SCSS variables in `_extensions/nexer/theme.scss`, so a team with licensed fonts can replace them later with minimal changes.

The live font files are loaded from Fontshare. If Fontshare is unavailable, the presentation falls back to local sans-serif fonts and remains usable.

## Quick start

Install [Quarto](https://quarto.org/), then render the sample deck:

```bash
quarto render template.qmd
```

Quarto will generate `template.html` locally so you can review the result in a browser.

## Use it as a template

This repository is published at `https://github.com/j-jayes/nexer-sass`.

To scaffold from it with Quarto, run:

```bash
quarto use template j-jayes/nexer-sass
```

Quarto will copy the extension and the starter deck into the target directory.

## How it works

The extension is defined in `_extensions/nexer/_extension.yml` and contributes a RevealJS format named `nexer-revealjs`.

Presentations use it like this:

```yaml
format:
  nexer-revealjs: default
```

The SCSS theme is wired through Quarto's native theme pipeline:

```yaml
theme:
  - default
  - theme.scss
```

This means Quarto compiles the stylesheet as an actual RevealJS theme rather than loading it as loose after-the-fact CSS.

The extension also registers `title-slide.html`, which gives the opening slide a dedicated layout instead of relying on the stock RevealJS title slide.

## Repository structure

- `template.qmd` - starter presentation demonstrating the system
- `_extensions/nexer/_extension.yml` - format definition and default RevealJS options
- `_extensions/nexer/theme.scss` - brand theme and utility classes
- `_extensions/nexer/title-slide.html` - custom title slide markup
- `_extensions/nexer/*.svg` - bundled Nexer logo and symbol assets
- `assets/screenshots/` - README preview images
- `scripts/capture-screenshots.R` - optional R helper for regenerating screenshots

## Customizing the template

Common changes teams are likely to make:

1. Update the message and slide content in `template.qmd`.
2. Swap free font approximations for licensed brand fonts in `_extensions/nexer/theme.scss`.
3. Adjust default footer, logo, dimensions, or RevealJS behavior in `_extensions/nexer/_extension.yml`.
4. Refine the opening layout in `_extensions/nexer/title-slide.html` if a different title-slide structure is needed.

## Regenerating screenshots

README screenshots can be regenerated from the locally rendered deck.

This repo includes `scripts/capture-screenshots.R`, based on the [`webshot2`](https://rstudio.github.io/webshot2/) R package. According to the `webshot2` documentation, the package captures HTML pages with a Chromium-based browser and supports viewport-sized screenshots via calls like `webshot(url, vwidth = 1600, vheight = 900, cliprect = "viewport")`.

Typical usage after rendering the deck:

```r
install.packages("webshot2")
source("scripts/capture-screenshots.R")
```

The current environment used to build this repo did not expose `Rscript`, so the checked-in screenshots were generated with browser automation instead. The R helper is included so the workflow remains reproducible in a normal R setup.

## License

The code and template files in this repository are available under the MIT license. See `LICENSE`.

## Brand and asset usage

Nexer names, logos, symbols, and other brand assets remain subject to Nexer brand guidelines.

This repository does not grant trademark rights or permission to misuse Nexer branding. If you distribute derivative presentations externally, review your company's brand and asset guidance first.
