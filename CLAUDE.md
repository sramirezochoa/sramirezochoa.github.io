# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A personal GitHub Pages site (`sramirezochoa.github.io`) for Saul Ramirez Ochoa — a single-page resume/portfolio. It is a static Jekyll site built automatically by GitHub Pages; there is no local build tooling (no Gemfile, no package.json) checked into the repo.

## Structure

- `index.md` — main column: About, Experience, Repositories.
- `_includes/profile.md` — left column top: name, headline, contact badges.
- `_includes/details.md` — left column bottom: Skills, Certifications, Education, Languages.
- `_layouts/default.html` — custom two-column layout (overrides the Minimal theme layout).
- `_config.yml` — Jekyll site config: sets `theme: jekyll-theme-minimal`, site `title`, `tagline`, `description`, and `cv_version`/`cv_updated` (shown in the page footer; update them whenever `docs/Saul_Ramirez_CV.pdf` changes). Style overrides live in `assets/css/style.scss`.
- `docs/`, `assets/` — static assets referenced from `index.md` — `docs/Saul_Ramirez_CV.pdf` (the downloadable resume, published from the CV project) and `assets/thumbnail.png` (social preview).

## Working in this repo

- There is no build/test/lint pipeline in the repo — GitHub Pages builds and serves the Jekyll site remotely on push. Changes are verified by pushing to the default branch and checking the live site.
- If local preview is ever needed, it would require adding standard Jekyll/Bundler setup (`Gemfile`, `bundle exec jekyll serve`) — this is not currently present, so don't assume those commands work out of the box.
- Content is authored directly in Markdown with occasional inline HTML/Liquid attributes (e.g. `{:target="_blank"}` for links opening in a new tab).
