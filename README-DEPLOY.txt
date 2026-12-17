# Cinehall PWA

Upload the contents of this folder to the **root** of your GitHub Pages repository.

Required structure:
- index.html
- manifest.webmanifest
- service-worker.js
- icons/icon-192.png
- icons/icon-512.png
- icons/icon-512-maskable.png

Then open the GitHub Pages HTTPS URL in Chrome on Android and choose:
**⋮ → Install app** (or **Add to Home screen**).

Notes:
- Keep all files at these exact relative paths.
- GitHub Pages must serve the site over HTTPS.
- The app shell can load from cache after a successful first visit.
- Cinehall's live room discovery, chat, screen sharing, and external connection library still need an internet connection.
