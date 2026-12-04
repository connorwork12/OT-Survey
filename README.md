# OT Site Survey

Offline-capable phone app for OT/ICS site surveys and audits: Survey → Zone → Cabinet → Devices → Connections, with photos.

All survey data and photos are stored on the device only (IndexedDB). Nothing is uploaded. Export a ZIP (photos + `cabinets.csv` + `connections.csv` + `backup.json`) after each visit.

Hosted with GitHub Pages. On iPhone: open the Pages link in Safari → Share → Add to Home Screen, launch once with signal, then it works offline.

To update: replace `index.html` and bump `VERSION` in `sw.js`.
