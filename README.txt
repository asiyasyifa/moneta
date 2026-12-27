MONETA — iOS PWA PACKAGE

This is a Progressive Web App package. It must be hosted on an HTTPS website before iOS can install it as a Home Screen app.

Files:
- index.html: Moneta app
- manifest.webmanifest: app name, icon, and standalone display settings
- sw.js: offline cache service worker
- icons/: app icons

Install on iPhone:
1. Upload the contents of this folder to an HTTPS static host (for example, GitHub Pages or Netlify).
2. Open the hosted URL in Safari on the iPhone.
3. Tap Share -> Add to Home Screen.
4. Keep "Open as Web App" enabled if shown, then tap Add.

Data:
- Moneta uses browser localStorage. Data stays in that browser profile on that device.
- Clearing Safari website data can erase local data. Export/restore backup is not included yet.
- This package does not sync data between devices.
