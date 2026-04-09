# Anomalica Brand

Shared visual identity for all Anomalica applications. This repository is the single source of truth for logos, colours, fonts, and design tokens.

## Contents

- `logo/` - the triangle mark, the full wordmark, and favicon variants
- `css/tokens.css` - colour palette, font definitions, semantic tokens, and light/dark mode values

## Usage

Any Anomalica application that needs to look like Anomalica imports from this repository. The CSS tokens file can be imported directly via a relative path (for local development) or as an npm dependency (for production builds).

## Reference

The visual identity is defined in [decision 0024](../anomalica/decisions/0024-visual-identity.md) in the meta repository.
