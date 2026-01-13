# site-builder Agents Guide

This repo is the compiler and static site. It consumes gpu-data and emits static assets.

## Build pipeline

* TOML -> validate -> normalize -> `dist/data.json`.
* Markdown posts -> front-matter -> HTML pages.
* Preact routes -> pre-rendered static pages.

## Key locations

* `build/`: build scripts (data compilation and site rendering).
* `src/`: Preact app, routes, and components.
* `posts/`: blog posts in Markdown with front-matter.
* `public/`: base HTML and static assets.
* `dist/`: build output (do not hand edit).

## Expectations

* Keep changes deterministic and suitable for CI.
* Do not commit generated output unless explicitly requested.
* Prefer updating build logic or templates over editing rendered HTML.
