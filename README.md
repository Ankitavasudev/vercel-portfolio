# Ankita Salaria — Portfolio

Single-file static portfolio. Dark, grid-backed, bento layout, no build step.

**Live:** https://ankitavasudev.github.io/vercel-portfolio/

## Run locally

```bash
python -m http.server 8080
```

Open http://localhost:8080

## Deploy on Vercel

1. Import this repo at [vercel.com/new](https://vercel.com/new)
2. Framework preset: **Other**
3. Build command: *(none)* · Output directory: `.`
4. Deploy

`vercel.json` already handles the static route.

## Stack

- Plain HTML/CSS/JS — no framework, no bundler
- Inter Tight + JetBrains Mono (Google Fonts)
- CSS-only spotlight hover, scroll reveal via `IntersectionObserver`
- Responsive down to 360px, respects `prefers-reduced-motion`
