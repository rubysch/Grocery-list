# Grocery List — iPhone 16 Pro (PWA)

A single-page shopping list with **Normal/Supermarket modes**, **day scaling**, and **PWA** support.

## Deploy (GitHub → Vercel)
1. Create a repo and push:
   ```bash
   git init && git add . && git commit -m "init: grocery list"
   gh repo create grocery-list --public -y
   git branch -M main
   git push -u origin main
   ```
2. In Vercel: **New Project** → Import from GitHub → pick the repo.
   - Framework: **Other**
   - Build command: **None**
   - Output dir: **/**
   - Deploy

## Local
Open `index.html` in your browser.

## Files
- `index.html` — the app (Hebrew RTL, iPhone‑optimized)
- `manifest.webmanifest` + `sw.js` — PWA
- `icons/` — app icons
- `vercel.json` — Vercel config
