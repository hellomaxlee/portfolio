# Portfolio

My personal website. One static page built with Astro.

**Live:** https://hellomaxlee.github.io/portfolio/

## What it does

- Lists the projects I have built and a set of side quests, each from a Markdown file.
- Ships almost no client JavaScript. One short inline script in `src/layouts/Base.astro` picks the color palette on each page load.
- Deploys to GitHub Pages on every push to `main`.

## Architecture

```mermaid
flowchart LR
    MD["src/content/projects/*.md"] --> Schema[src/content.config.ts collection schema]
    Schema --> Page[src/pages/index.astro]
    Map[src/components/NetworkMap.astro] --> Page
    Card[src/components/ProjectCard.astro] --> Page
    Base["src/layouts/Base.astro: shell + inline palette script"] --> Page
    CSS[src/styles/tokens.css + global.css] --> Base
    Public["public/: favicon, portrait, life-dashboard screens"] --> Build
    Page --> Build["bun run build (astro build)"]
    P404[src/pages/404.astro] --> Build
    Build --> Dist[(dist/)]
    Dist --> Actions[".github/workflows/deploy.yml on push to main"]
    Actions --> Pages[GitHub Pages, served under /portfolio]
```

## Stack

`Astro` · `TypeScript` · `Bun` · `GitHub Actions` · `GitHub Pages`

## Run locally

```bash
bun install
bun run dev      # http://localhost:4321/portfolio
bun run check
bun run build
```

## Adding a project

Add a Markdown file to `src/content/projects/`. Project rules are in `AGENTS.md`.
