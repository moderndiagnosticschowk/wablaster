# WA Blaster PWA — Setup Guide

## What's Included
```
wablaster-pwa/
├── index.html        ← Main app
├── manifest.json     ← PWA manifest (name, icons, display mode)
├── sw.js             ← Service worker (offline caching, updates)
├── icons/            ← App icons (all sizes for all platforms)
│   ├── icon-72.png
│   ├── icon-96.png
│   ├── icon-128.png
│   ├── icon-144.png
│   ├── icon-152.png
│   ├── icon-192.png
│   ├── icon-384.png
│   └── icon-512.png
└── README.md         ← This file
```

---

## How to Install as a Desktop App

### Option A — Serve Locally (Recommended)

PWAs require HTTPS or localhost to install. Use any local server:

**Using Python (easiest):**
```bash
cd wablaster-pwa
python3 -m http.server 8080
```
Then open: http://localhost:8080

**Using Node.js:**
```bash
npx serve wablaster-pwa
```

**Using VS Code:**
Install the "Live Server" extension → right-click `index.html` → Open with Live Server

---

### Option B — Host on GitHub Pages (Free HTTPS)

1. Create a GitHub repo
2. Upload all files in the `wablaster-pwa/` folder
3. Go to Settings → Pages → Deploy from main branch
4. Visit your `https://yourusername.github.io/reponame`

---

### Option C — Host on Netlify (Drag & Drop)

1. Go to https://netlify.com → "Add new site" → "Deploy manually"
2. Drag the entire `wablaster-pwa/` folder
3. Get instant HTTPS URL

---

## Installing the PWA

Once you open the app on `localhost` or any HTTPS URL:

### Chrome / Edge / Brave (Desktop)
- Look for the **install icon** (⊕) in the address bar right side
- Or click the **"⬇️ Install App"** button in the app header
- Or: Chrome menu (⋮) → "Install WA Blaster"

### Chrome on Android
- Tap the 3-dot menu → "Add to Home Screen"
- Or tap the install banner that appears

### Safari on iOS
- Tap the Share button → "Add to Home Screen"

---

## PWA Features

| Feature | Detail |
|---|---|
| **Offline support** | App works without internet after first load |
| **Auto updates** | Service worker checks for updates, prompts user |
| **Window Controls Overlay** | Custom titlebar in desktop PWA mode |
| **App shortcuts** | Right-click app icon for quick actions |
| **Native feel** | No browser chrome, standalone window |
| **Resizable** | Drag the divider between panels |

---

## Usage

1. Click **"Open WhatsApp Web"** → sign in once
2. Upload your `.xlsx` or `.csv` contacts file
3. Write your message with `{name}` variables
4. Click **"↗ Open"** per contact, or **"Open All Chats"** for bulk
5. Manually press **Send** in each WhatsApp chat

---

## WhatsApp Policy Compliance

- ✅ No auto-sending — user always presses Send manually
- ✅ Uses official `wa.me` deep links
- ✅ No puppeteer, selenium, or browser automation
- ✅ No backend, no data stored externally

---

## Tech Stack

- Vanilla HTML/CSS/JS (no framework required)
- SheetJS (xlsx) for Excel parsing
- PWA: Web App Manifest + Service Worker
- All data stored locally (localStorage + memory)
