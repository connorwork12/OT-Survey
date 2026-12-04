# OT Site Survey

Offline-capable phone app for OT/ICS site surveys and audits: Survey → Zone → Cabinet → Devices → Connections, with photos.

All survey data and photos are stored on the device only (IndexedDB). Nothing is uploaded. Export a ZIP (photos + `cabinets.csv` + `connections.csv` + `backup.json`) after each visit.

Hosted with GitHub Pages. On iPhone: open the Pages link in Safari → Share → Add to Home Screen, launch once with signal, then it works offline.

To update: replace `index.html` and bump `VERSION` in `sw.js`.

## Paper fallback

`form.pdf` is a three-page A4 cabinet sheet (cabinet + checks + devices, device security, connections/cabling) that matches the app's fields. In the app, use **Scan paper form** on a cabinet (or **+ From paper form** on a zone) to photograph the sheets; the scan stays pinned at the top of the screen while you type the values in.
