# Camera Report PWA — Setup Instructions

## What it is
A Progressive Web App (PWA) for 2nd ACs to fill out camera reports. Works fully offline, installs to your iPhone home screen like a native app — no App Store needed.

---

## How to put it on your iPhone (2 options)

### Option A — Host for free on GitHub Pages (Recommended)

1. Create a free GitHub account at github.com
2. Create a new repository, name it `cam-report` (make it **Public**)
3. Upload all 3 files: `index.html`, `manifest.json`, `sw.js`
4. Go to **Settings → Pages**, set source to `main` branch, click Save
5. Your URL will be: `https://YOUR-USERNAME.github.io/cam-report`
6. Open that URL in **Safari on your iPhone**
7. Tap the **Share button (□↑)** → **Add to Home Screen**
8. Done — it's on your home screen, works offline, looks native

### Option B — Host locally on your Mac (same Wi-Fi)

1. Install Node.js from nodejs.org
2. In Terminal, navigate to the folder with these files
3. Run: `npx serve .`
4. Note the local IP shown (e.g. `http://192.168.1.100:3000`)
5. Open that URL in Safari on your iPhone (must be on same Wi-Fi)
6. Tap Share → Add to Home Screen
   
Note: Option B only works while your Mac is running the server.

---

## Features
- **Step-by-step form** with progress bar (4 steps: Production, Camera, Rolls, Notes)
- **Unlimited rolls** per report with full metadata per roll:
  - Roll ID, Camera designation (A/B/C/D/E)
  - Scene(s), Takes, Focal length, T-stop/Iris, ISO/EI
  - Filters, INT/EXT, DAY/NIGHT, description
- **All major cameras** in dropdown (ARRI, RED, Sony, Blackmagic, Canon, Panavision)
- **All major codecs** and resolutions
- **Draft / Complete** status
- **Export** as plain text (uses iOS Share Sheet — can AirDrop, email, text)
- **Offline** — works with no internet after first load
- **Auto-saves** as draft
- **Dark theme**, clean and legible on set

---

## App Icon
The app uses a default icon. To add a custom icon:
1. Create a 192×192 PNG and a 512×512 PNG
2. Name them `icon-192.png` and `icon-512.png`
3. Upload them alongside the other files
