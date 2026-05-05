# MedStock PWA — Medicine Inventory Manager

A fully offline-capable Progressive Web App for managing medicine inventory.

## Files
```
medstock-pwa/
├── index.html       ← Main app (entire UI + logic)
├── manifest.json    ← PWA manifest (name, icons, theme)
├── sw.js            ← Service worker (offline caching)
└── icons/
    ├── icon-192.png
    └── icon-512.png
```

## Features
- Add / edit / delete medicines with full details
- Track supplier receipts and medical store dispatches
- Expiry date tracking with colour-coded status
- Purchase price, sell price, profit calculation
- Print reports (full inventory, by supplier, expiring, expired, profit)
- Export CSV reports
- Backup and restore data as JSON
- Works fully offline (PWA / service worker)
- Installable on Android, iOS, Windows, macOS, Linux

## How to deploy (free options)

### Option 1 — GitHub Pages (recommended, free)
1. Create a GitHub account at https://github.com
2. Create a new repository (e.g. `medstock`)
3. Upload all files keeping the same folder structure
4. Go to Settings → Pages → Source: Deploy from branch → main → / (root)
5. Your app will be live at: `https://yourusername.github.io/medstock`

### Option 2 — Netlify Drop (instant, no account needed)
1. Go to https://app.netlify.com/drop
2. Drag and drop the entire `medstock-pwa` folder
3. Get an instant public URL

### Option 3 — Vercel
1. Install Vercel CLI: `npm i -g vercel`
2. Run `vercel` inside the medstock-pwa folder
3. Follow prompts — your app will be live in seconds

### Option 4 — Run locally
Open `index.html` directly in your browser.
Note: Service worker requires HTTPS or localhost to register.
For local testing with SW: `npx serve .` or `python3 -m http.server 8080`

## Install as app (after deploying)
- **Android**: Open in Chrome → tap "Add to home screen"
- **iOS**: Open in Safari → Share → Add to Home Screen
- **Desktop**: Look for the install icon in the browser address bar

## Data storage
All data is stored in your browser's localStorage. Use Backup/Restore
to transfer data between devices or browsers.
