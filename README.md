# SmartMeasurementApp

Interactive prototype of **القياس الذكي (Smart Measure)**, built from SRS v1.0.

- `index.html` — the engineer's mobile app demo (splash, onboarding, login, projects, room editor with simulated Bluetooth laser, photo annotation, measurements, export, tasks, settings). It opens in a phone frame on desktop and full screen on a phone.
- `full/index.html` — the full prototype with all four surfaces: engineer app, engineers/supervisors panel, admin panel, client portal.

Static HTML with no build step. Deployed to GitHub Pages by `.github/workflows/static.yml` on every push to `main`.

Sample data only. The laser device is simulated, and export and share do not create real files.
