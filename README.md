# Injection Tracker

An offline-ready app for injection scheduling, site rotation, history, and unit calculations.

The Calculator tab includes a testosterone dose-to-volume converter and a reconstitution calculator for retatrutide (Reta) or other peptides. Both split an entered prescribed weekly total across a selected clinician-directed schedule (once weekly, twice weekly, or every other day) and show the amount and volume per injection. The every-other-day option uses a 14-day average and notes the alternating 4-shot/3-shot 7-day periods. The calculators display the syringe sizes supplied by the user, but do not verify equipment suitability. These are arithmetic aids only: enter amounts and preparation details from clinician, pharmacy, and product-label instructions. They do not recommend or verify doses, products, or preparation methods. Calculator inputs are not saved.

The Reta weight-loss timeline planner creates an illustrative 52-week planning line from starting weight to goal weight and displays an entered clinician-prescribed Reta dosage per injection. It does not predict Reta outcomes, prescribe doses or weight-loss rates, or account for individual medical factors. Its three pace options only change how an entered total loss is distributed across the 52-week planning period.

## Run locally

```bash
python3 -m http.server 4173
```

Open `http://localhost:4173`. No build step is needed.

## Install on a phone

The app must be served over HTTPS to install on a phone. Run **Deploy to GitHub Pages** from the Actions tab; the workflow enables Pages and publishes the app at:

https://hicks191996-beep.github.io/Injection-tracker/

Open the published URL in your phone's browser. In Android Chrome, choose **⋮ → Install app** or **Add to Home screen**. On iPhone, open the page in Safari and choose **Share → Add to Home Screen**.
