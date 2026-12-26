PITCHPULSE AI - ANDROID UPGRADE

CONTENTS
- index.html: upgraded app
- manifest.webmanifest: install metadata
- sw.js: basic offline shell cache
- icon.svg: app icon

WHAT WORKS IN THIS BUILD
- Local prediction tracker with pending/won/lost/void statuses
- Win-rate and net-result calculations
- Decimal odds return/profit calculator
- JSON export/import backup
- Mobile-friendly layout and PWA metadata/service worker
- Existing seven market categories and analysis UI preserved

IMPORTANT LIMITATIONS
- Live fixtures, live odds, injury/news feeds and AI-generated predictions are NOT connected. The original HTML had an empty Gemini API key. This build deliberately does not fabricate live events or expose a private API key in browser code.
- Local tracker data is stored in this browser/device. Clearing browser site data may erase it; export backups regularly.
- Offline/PWA installation requires hosting these files on an HTTPS website. Opening index.html directly from Downloads does not enable service workers or full PWA installation.
- Tailwind, Lucide and Google Fonts are loaded from CDNs; the app shell can cache after first online visit, but those external assets may not be available offline unless cached by the browser.

ANDROID INSTALL
1. Upload/extract all four files to one HTTPS static-hosting folder (keep their names and same folder).
2. Open the hosted index.html in Chrome on Android.
3. Tap Chrome menu (three dots) > Install app or Add to Home screen.
4. Open once online so the service worker can cache the app shell.

No paid API is required for the local tracker tools.
