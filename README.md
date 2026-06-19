<p align="center">
  <img src="assets/banner.png" alt="zellij-tabmap — map your terminal world" width="800">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Astro-6.x-BC52EE?logo=astro&logoColor=white" alt="Astro">
  <img src="https://img.shields.io/badge/Tailwind%20CSS-4.x-38BDF8?logo=tailwindcss&logoColor=white" alt="Tailwind CSS">
  <img src="https://img.shields.io/badge/Cloudflare%20Workers-edge-F38020?logo=cloudflare&logoColor=white" alt="Cloudflare Workers">
  <img src="https://img.shields.io/badge/build-bun-000000?logo=bun&logoColor=white" alt="bun">
  <img src="https://img.shields.io/github/license/GeneralD/zellij-tabmap-site" alt="License">
</p>

# zellij-tabmap-site

The official landing page for **[zellij-tabmap](https://github.com/GeneralD/zellij-tabmap)** —
a zellij plugin that replaces the thin one-row tab bar with a tactical,
color-coded **minimap of every tab's pane layout**.

A static, zero-runtime-JS site built with **Astro + Tailwind**, designed as a
cyberpunk tactical-HUD "map of your terminal world", and deployed to
**Cloudflare Workers** static assets with Git-connected auto-deploy.

🔗 **Live:** <https://zellij-tabmap-site.yumejustice.workers.dev> · 🧩 **Plugin:** [GeneralD/zellij-tabmap](https://github.com/GeneralD/zellij-tabmap)

## Develop

```bash
bun install      # install deps
bun run dev      # local dev server at localhost:4321
bun run build    # static build → ./dist/
bun run preview  # preview the build locally
```

## Deploy

The site deploys to Cloudflare Workers static assets. Every push to `main`
triggers a [Workers Build](https://developers.cloudflare.com/workers/ci-cd/builds/)
(Git integration) that runs `bun run build` and ships `./dist/` to the edge.

```bash
bun run build && wrangler deploy   # one-off manual deploy
```

Config lives in [`wrangler.jsonc`](wrangler.jsonc) — a static-assets-only Worker
(no server script), serving `dist/` with `404.html` fallback.

## Design

The visual design follows [**ui-ux-pro-max**](https://www.npmjs.com/package/uipro-cli)
design intelligence: a "code dark + run green" palette, JetBrains Mono / IBM
Plex Sans pairing, and a tactical-HUD layout. The hero recreates the real
plugin's color-coded pane minimap in pure CSS — the active tab lifts forward,
each pane keeps a stable identity hue, just like the plugin itself.

## License

[MIT](LICENSE)
