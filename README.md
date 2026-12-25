# Injection Tracker

An offline-ready PWA for testosterone and Reta injection schedules and site rotation.

## Features

- Injection schedule tracking
- Site rotation guidance
- On-device local storage
- JSON import and export
- ICS calendar export
- Installable PWA behavior

## Install on a phone

Enable GitHub Pages once in the repository: **Settings → Pages → Build and deployment → Source → GitHub Actions**. Then run **Deploy to GitHub Pages** from the Actions tab. Future app changes publish automatically at:

https://hicks191996-beep.github.io/Injection-tracker/

After the deployment workflow succeeds, open that URL in your phone's browser. On Android, use the browser menu and choose **Install app** or **Add to Home screen**. On iPhone, open it in Safari, tap **Share**, then **Add to Home Screen**. The first visit must be online; after it loads once, the app shell is cached for offline use.

## Run locally

```bash
python3 -m http.server 4173
```

Open `http://localhost:4173`. Service workers are also available on localhost.

The app's manifest, icons, service worker, and Tailwind styles are served as static files, so no build step is needed.
