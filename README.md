# timothymcmack.in

Personal site built with [Astro](https://astro.build/) using styles from a previous site built on [Minimal Mistakes](https://github.com/mmistakes/minimal-mistakes).

https://timothymcmack.in/

## Development

Requires Node.js (CI uses Node 26).

```bash
npm install
npm run dev      # dev server at http://localhost:4321
npm run build    # production build to dist/
npm run preview  # preview production build locally
```

## Project structure

```
src/
  components/      Masthead, AuthorSidebar, Footer, ThemeToggle
  layouts/         Base.astro, SidebarLayout.astro, SplashLayout.astro
  pages/           index, resume, portfolio, 404, blog/, tags/
  content/blog/    blog posts (Markdown), not currently published
  content.config.ts  blog collection schema (title, tags, toc)
  data/            YAML content for the pages (see below)
public/
  assets/
    css/           main.css (compiled Minimal Mistakes CSS), dark-mode.css
    js/            portfolioTags.js (portfolio tag filter), main.min.js (Minimal Mistakes)
    images/        site images
    TimothyMcMackin.pdf  PDF resume linked from the resume page
source/            full-size originals of portfolio screenshots (not served)
```

## Editing content

Most page text lives in YAML files in `src/data/`, which the pages read at build time with `js-yaml`:

- `index.yml`: home page intro text.
- `navigation.yml`: masthead links.
- `portfolio.yml`: portfolio entries. Each entry has a title, URL, image, alt text, description, and tags. Entries with `default: true` appear under the **Featured** filter; the tag buttons on the page are generated from the tags in this file.
- `resume_*.yml`: resume sections with data used by `resume.astro`.

## Dark mode

The masthead has a theme toggle that cycles light, dark, and system themes. An inline script in `Base.astro` applies the saved preference from `localStorage` before the page renders. Dark-mode styles are in `public/assets/css/dark-mode.css`.

## Deployment

- Pushes to `main` build and deploy to GitHub Pages via `.github/workflows/deploy.yml`.
- Pull requests deploy a preview to Vercel via `.github/workflows/preview.yml`, which comments the preview URL on the PR. This workflow needs the `VERCEL_TOKEN`, `VERCEL_ORG_ID`, and `VERCEL_PROJECT_ID` repository secrets.
