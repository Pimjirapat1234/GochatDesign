# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a **static UI/UX prototype** for an E-Commerce Login page. The entire project is a single self-contained `Index.html` file with no build system, no dependencies, and no framework.

## Development

- **Run locally**: Open `Index.html` in a browser, or use VS Code Live Server (configured on port 5501)
- **No build step, no tests, no linting** — this is a pure HTML/CSS/JS prototype

## Architecture

`Index.html` (~1195 lines) contains everything inline:

1. **CSS custom properties (design tokens)** in `:root` — gradients, colors, typography, spacing, radius, shadows
2. **Dark mode** via `[data-theme="dark"]` attribute overrides
3. **Two viewport frames** rendered side-by-side:
   - **Web frame** (1200px) — split-panel layout with hero/branding left, login form right
   - **Mobile frame** (375px) — stacked layout with the same login flow
4. **Interactive flows** (vanilla JS at bottom):
   - Email/password login with validation
   - OTP phone verification with auto-advancing digit inputs and countdown timer
   - Social login buttons (Google, Facebook, Apple, LINE)
   - Success overlay state
   - Dark mode toggle

## Key Conventions

- **Language**: Thai (`lang="th"`) — all UI copy is in Thai
- **Font**: LINE Seed Sans TH (loaded from Google Fonts)
- **Icons**: Font Awesome 6.5.1 (CDN)
- **Design tokens**: All styling uses CSS custom properties (`--text-primary`, `--space-lg`, `--radius-md`, etc.) — modify tokens in `:root` rather than hardcoding values
