AUTOTRADE PRO v3.9 — FINAL OAUTH + PWA BUILD

IMPORTANT: upload the CONTENTS of this ZIP to the ROOT of the GitHub Pages repository.
Do NOT upload the ZIP file itself and do NOT put the files inside another folder.

Required root files:
- index.html
- callback.html
- config.js
- manifest.json
- sw.js
- .nojekyll
- icons/icon-192.png
- icons/icon-512.png

Deriv OAuth redirect URL for this build:
https://huga181.github.io/AutoTrendPro-3.4/callback.html

Deriv Client ID:
349b32omCID7xSOPWIuio

Worker:
https://autotradepro-oauth.ntshwanetombstones.workers.dev

The old redirect ending in /callback/ is intentionally NOT used in v3.9. The root callback.html avoids GitHub Pages directory-routing 404s.

PWA:
- HTTPS GitHub Pages
- manifest with 192x192 and 512x512 PNG icons
- service worker
- standalone display
- install button plus Chrome menu fallback

After uploading, wait for GitHub Pages to deploy, then open:
https://huga181.github.io/AutoTrendPro-3.4/

If Chrome still shows the old version, close the old tab, clear the site's storage/cache, and reopen the URL.
