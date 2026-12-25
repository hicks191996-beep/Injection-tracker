# Injection Tracker

An offline-ready app for injection scheduling, site rotation, history, and unit calculations.

The Calculator tab includes a dose-volume converter and a peptide reconstitution calculator. These are arithmetic aids only; they do not recommend doses or replace clinician and product-label instructions. Calculator inputs are not saved.

## Run locally

```bash
python3 -m http.server 4173
```

Open `http://localhost:4173`. No build step is needed.

## Install on a phone

The app must be served over HTTPS to install on a phone. Run **Deploy to GitHub Pages** from the Actions tab; the workflow enables Pages and publishes the app at:

https://hicks191996-beep.github.io/Injection-tracker/

Open the published URL in your phone's browser. In Android Chrome, choose **⋮ → Install app** or **Add to Home screen**. On iPhone, open the page in Safari and choose **Share → Add to Home Screen**.
