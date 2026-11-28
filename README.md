# ZiJie Duan · 段子杰

Personal website, deployed to GitHub Pages on every push to `main`. Chinese
lives at `/`, English at `/en/`.

## Structure

- `public/index.html`, `public/en/index.html`: the homepage. One WebGL
  megastructure sits behind everything. Five gates fly the camera to five
  structures, one per direction (systems, workbench, voice and language, reach,
  lab), and the chapter under each gate tells that direction in full.
  Inside a chapter, pinned figures unfold in steps: there the wheel is read as
  steps (one notch, one group of content; spun fast, whole pages), not as
  distance. The page has a score generated in the browser with Web Audio (no
  audio files); it is announced on entry and plays only if the visitor chooses.
- `public/projects/index.html`, `public/en/projects/index.html`: the archive, a
  strata chart by year and a filterable index of the public repositories.
- `public/fonts/`: self-hosted subsets of Archivo, Martian Mono, Doto and Noto
  Sans SC (SIL Open Font License 1.1).
- `src/pages/[app]/`, `src/content/docs/`: app pages and their policy documents
  (Astro), unchanged. The routes `/<app>/<kind>/` and `/en/<app>/<kind>/` must
  stay available.

The four pages in `public/` are generated, not edited by hand. Their sources
(the shell, the five chapters and the build scripts) live in a separate design
repository; `python3 site.py <this repo>/public` writes them here. Each URL sets
its own language on load; the in-page toggle switches in place.

The app and document pages still use the earlier layout (`src/layouts/Base.astro`),
whose quick search reads the older snapshot in `src/data/projects.json`.

## Content rules

- The homepage includes private or unreleased projects (Meadow, Trinity, Utter,
  冲洗) at description level, marked as private. Decided by the owner on
  2026-11-28; this replaces the earlier rule that excluded them.
- Akiko-no-Hikari is not listed on the homepage or in the archive.
- No analytics and no third-party requests: fonts are served from this site.
- No sound without the visitor's choice. The choice is kept in the browser's
  local storage; nothing is sent anywhere.
- No email address on the homepage. Documents use `{{email}}` from
  `site.config.mjs`.

## Verification

Run `npm run build` and `npm run preview`. Check `/`, `/en/`, `/projects/`,
`/en/projects/` in light and dark, on a phone width and a desktop width, and
that every `/<app>/<kind>/` route still answers.

## Add or change a document

Each document is one Markdown file per language:

```
src/content/docs/zh/<app>/<kind>.md
src/content/docs/en/<app>/<kind>.md
```

`<kind>` is one of `privacy`, `terms`, `beta`, `support` (the order they are
listed in is set in `site.config.mjs`). Front matter:

```yaml
---
title: 隐私政策
updated: 2026-10-31 # shown as "最后更新 / Last updated"
summary: One line shown on the app page.
---
```

In the text, `{{owner}}`, `{{email}}` and `{{site}}` are filled in from
`site.config.mjs` (the owner in the document's language).

The page appears at `/<app>/<kind>/` (Chinese) and `/en/<app>/<kind>/`
(English), for example `/utter/privacy/` and `/en/utter/privacy/`.

## Add an app

Add it to `apps` in `site.config.mjs` (slug, name, taglines, TestFlight link),
then add its documents as above.

## Run locally

```sh
npm install
npm run dev      # http://localhost:4321
npm run build    # writes dist/
```
