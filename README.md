# INFINITE — Generative Art Studio

A browser-based generative artwork built with React, TypeScript, Vite, and Canvas 2D. The canvas draws a procedurally generated organic silhouette as a continuously cycling stack of colored paper-like layers.

## Run locally

Install Node.js 18 or newer, then run:

```sh
npm install
npm run dev
```

Open the local URL printed by Vite. To create and preview a production build:

```sh
npm run build
npm run preview
```

## Deploy to GitHub Pages

The GitHub Actions workflow builds the app and publishes the generated `dist` directory when changes are pushed to `main`. In the repository's **Settings → Pages**, set the build and deployment source to **GitHub Actions**. The workflow sets `GITHUB_PAGES=true` to use this repository's `/Infinite/` project path.

## Deploy to Vercel

Use the Vite framework preset, `npm run build` as the build command, and `dist` as the output directory. Default builds use `/` as the asset base for root-hosted sites. Leave `GITHUB_PAGES` unset on Vercel.

## Controls

- Draw a replacement silhouette with a mouse, trackpad, or touchscreen; use **Reset shape** to restore the original.
- Select a preset palette or customize two or three colors.
- Adjust animation speed, contour spacing, layer count, rotation, and shape complexity.
- Reverse the travel direction, pause/resume, or reset the complete artwork.
- The animation starts paused when the operating system requests reduced motion.
