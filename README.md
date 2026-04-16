# Penn State Beamer slide theme

Unofficial Beamer theme modeled on Penn State’s “Shield Overlay” slide look. This is not an official university product; use [Penn State’s brand resources](https://brand.psu.edu/) for authoritative guidance and compliance.

## Why this exists

The project is meant to support **accessible**, text-first slide workflows. I prefer **LaTeX and Beamer** over PowerPoint for writing and revising talks, while still using a familiar Penn State visual style.

## Requirements

- A TeX distribution with Beamer (e.g. TeX Live, MacTeX, MiKTeX)
- `pdflatex`
- Theme images in `PennStateBeamer/images/` (`psu-shield-overlay.png`, `psu-mark-darkbg.png`). The copies in this repository are minimal placeholders so the example compiles; swap in your own brand-compliant artwork if you use this theme seriously.

## Layout

- `PennStateBeamer/beamerthemePennStateSlideTheme.sty` — theme
- `PennStateBeamer/images/` — graphics used by the theme
- `main.tex` — example presentation (compile from the repository root)

## Usage

1. Copy or clone this repository.
2. Edit `main.tex`: set `\title`, `\subtitle`, `\author`, `\institute`, and `\date` as needed.
3. From the directory that contains `main.tex`, run:

   ```bash
   pdflatex main.tex
   pdflatex main.tex
   ```

   Run `pdflatex` **twice** so slide numbers in the footer stabilize.

If your project keeps the theme elsewhere, set `\renewcommand{\PSUImagePath}{...}` **before** `\usetheme{PennStateSlideTheme}` so image paths resolve correctly.

## Options

- Footer mark: `\usetheme[nologo]{PennStateSlideTheme}` hides the PSU mark in the footer.
