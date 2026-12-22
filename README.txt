FITTRACK OFFLINE

Files:
- index.html: app interface
- app.js: workout logging, charts, calendar, routines, backup/restore
- manifest.webmanifest and icon.svg: installable app metadata
- sw.js: offline app-shell cache
- Themes: Forest, Midnight, Ocean, Light, Sunset, and Lavender (select in Data tab)

IMPORTANT:
This is a Progressive Web App (PWA). For install support and service-worker offline caching,
publish these files to a static HTTPS host (for example GitHub Pages). Open the HTTPS URL once
while online, then use your phone browser's menu -> Install app / Add to Home Screen.
After the first successful load, the app shell is cached and can open offline.

Workout data is stored locally in the browser's localStorage. It is not synced to the cloud.
Export a JSON backup regularly. Clearing browser/site data can erase the records.
