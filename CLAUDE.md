# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

Personal portfolio / online CV for Emmanuel Oduro-Okyireh, a static single-page site. It has no build step, package manager, framework, linter or tests: `index.html` + `style.css` are served as-is.

To preview, open `index.html` in a browser, or serve the folder (e.g. `python -m http.server`) so `defer`red scripts and relative asset paths load the way they will in production.

## Referenced but not yet in the repo

`index.html` depends on files that are not committed:
- `arcade.js`: logic for the "Light the LED" puzzle in `#arcade`
- `globe.js`: draws on `<canvas id="globe" width="680" height="400">` in the Ozone Pulse card
- `assets/eoo.png` (logo + favicon), `assets/board.webp` (hero image), `assets/Emmanuel-Oduro-Okyireh-CV.pdf` (CV download)

When writing these, keep to the existing hooks below rather than changing the markup.

## Contracts between HTML, CSS and the missing JS

**LED puzzle (`arcade.js`).** `#board` is a 4-column CSS grid (`38px 62px 62px 48px`) laid out as two rows: `BAT`, tile, tile, `#lamp` / empty span, tile, tile. Each `button.tile` holds a `span.wire` whose `::before`/`::after` draw an L-shaped wire (top + right arms), so rotating the tile (e.g. a CSS `transform: rotate()`) changes which edges it connects. Each click rotates a tile clockwise; the first move starts a timer. Expected states:
- `#lamp.lit` is the solved style (glow already defined in CSS)
- `#status` is an `aria-live="polite"` region for progress/result text (starts as "Circuit open")
- `#reset` generates a new puzzle

**Globe (`globe.js`).** The canvas sits absolutely inside `.earth` with `object-fit: cover` over a blue radial-gradient background, and the container is `aria-hidden`, so it's purely decorative. Respect `prefers-reduced-motion` (the CSS already does this for scrolling).

**Donate button.** The CSS shows/hides based on the `href` attribute: while `#donate` has `href=""` the button is hidden and the following `.pending` "coming soon" note shows; once a Paystack URL is set, the button appears and the note hides. Enabling donations only needs the `href` filled in.

## Styling conventions

- Dark theme driven by CSS custom properties in `:root` (`--black`, `--panel`, `--border`, `--white`, `--muted`, `--blue`, `--solid`, `--mono`). Use these instead of new hard-coded colours.
- `.shell` is the centred page-width container; `.section` gives standard section padding and divider; `.split` is the 2-column grid used by Background, Arcade and Contact.
- Section headings follow the pattern `<p class="eyebrow"><span class="rule"></span>Label</p><h2>Title<span>.</span></h2>`.
- Responsive breakpoints are at `760px` (grids collapse to one column) and `430px`.
- Accessibility features in place: skip link, `:focus-visible` outlines, `aria-label`s on nav/brand, alt text. Keep these when editing.

## Repo

Git remote `origin` → `github.com/tjay16prime/Personal-Portfolio`, branch `main`.
