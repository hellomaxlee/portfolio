# portfolio

Max Lee's personal website. One static page built with Astro. The only client JavaScript is one short inline script in `src/layouts/Base.astro` that picks the colour palette on each page load.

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

```
bun install
bun run dev      # http://localhost:4321/portfolio
bun run check
bun run build
```

To add a project, add a Markdown file to `src/content/projects/`. Project rules are in `AGENTS.md`.
