PINK DAILY PLANNER — screenshot-matched offline PWA

This folder contains the planner app, install manifest, icons, and offline service worker.

IMPORTANT: iPhone requires a secure HTTPS website to install a Home Screen web app and run its service worker. A ZIP or local HTML file cannot install itself as an offline Home Screen app.

One-time setup:
1. Publish the CONTENTS of this folder to the root of an HTTPS static host.
2. Open the HTTPS URL in Safari while online.
3. Wait for the page to finish loading; then Share > Add to Home Screen > Add.
4. Launch the new Home Screen icon once while online.
5. Test offline by turning off Wi-Fi and cellular data.

Tasks are saved in local browser storage on this device. Do not clear Safari website data if you want to keep them.
