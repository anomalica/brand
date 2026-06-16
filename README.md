# Anomalica Brand

Shared visual identity for all Anomalica applications. This repository is the single source of truth for logos, colours, fonts, and design tokens.

## Contents

- `visual-identity.md` - the authoritative visual-identity reference (logo, colour, typography, name treatment)
- `logo/` - the triangle mark, the full wordmark, and favicon variants
- `css/tokens.css` - colour palette, font definitions, semantic tokens, and light/dark mode values
- `design-board/` - working brand board, typography samples, and language-coverage analysis

## Usage

Any Anomalica application that needs to look like Anomalica imports from this repository. The CSS tokens file can be imported directly via a relative path (for local development) or as an npm dependency (for production builds).

## Reference

The visual identity is fully specified in [`visual-identity.md`](visual-identity.md), the authoritative reference (moved here from meta-repository decision 0024 in the 2026-06 decision-records reorganisation).
