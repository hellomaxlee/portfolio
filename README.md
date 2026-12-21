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
    MD["Project<br/>Markdown"] --> Schema["Collection<br/>schema"]
    Schema --> Page["Index page"]
    Map["Network map"] --> Page
    Card["Project card"] --> Page
    Base["Base layout"] --> Page
    CSS["Style tokens"] --> Base
    Public["Public<br/>assets"] --> Build["Astro build"]
    Page --> Build
    P404["404 page"] --> Build
    Build --> Dist[("dist")]
    Dist --> Actions["GitHub<br/>Actions"]
    Actions --> Pages["GitHub<br/>Pages"]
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
