# Francisca Allen — Art Portfolio

A one-page art portfolio with four clickable visual directions, live at
[franciscaallen.app](https://franciscaallen.app).

## Themes

1. **Gallery Minimal** — warm ivory, terracotta, editorial serif
2. **Midnight Atelier** — deep indigo, antique gold, candlelit drama
3. **Botanical** — moss, sage, and clay with organic curves
4. **Pop Editorial** — hot pink, lilac, butter yellow, bold type

Pick a theme with the buttons at the top of the page. The choice is saved in
the browser and reflected in the URL hash (e.g. `#theme=midnight`), so a
specific direction can be shared by link.

## Structure

- `index.html` — the whole site (markup, styles for all four themes, script)
- `src/worker.js` — Cloudflare Worker that serves the page; generated from
  `index.html` by `scripts/build-worker.mjs`
- `wrangler.toml` — Worker + custom domain configuration

## Develop

Open `index.html` in a browser, or serve the folder:

```sh
python3 -m http.server 8000
```

## Deploy (Cloudflare Workers)

```sh
node scripts/build-worker.mjs
npx wrangler deploy
```

The Worker is attached to the custom domain `franciscaallen.app`
(see `wrangler.toml`).

## Next steps

- Replace the placeholder SVG artworks with real pieces
- Choose the winning theme and refine typography/spacing around it
- Add individual artwork pages and an exhibitions list
