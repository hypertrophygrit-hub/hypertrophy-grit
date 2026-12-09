# Hypertrophy Coach — installable training app

A simple, efficient hypertrophy training and planning app.
No account, no cloud: all data stays on your phone.

## What it does

- **Train:** pick a day, log reps and weight per set, rest timer
  (90s / 3min) with vibration when time is up.
- **Automatic progression:** every exercise has a progression rule —
  - *Double:* hit the top of the rep range on all sets → weight goes
    up by your chosen increment next session.
  - *Linear:* hit the minimum reps on all sets → weight goes up.
  - *Reps:* bodyweight work — beat your total reps.
  - *None:* manual.
- **Programmes:** build and edit your own — days, exercises, sets,
  rep ranges, starting weights, increments, RPE caps.
  Your Block 4 draft is preloaded as the starting programme.
- **History:** every workout saved, with a progress chart per exercise.
- **Backup:** export/import your data as a JSON file.

## How to install it on your phone (free, 2 minutes)

The app is a PWA — it installs from the browser and then works
offline like a normal app. It just needs to be hosted somewhere
with HTTPS. Easiest options:

### Option A — Netlify Drop (no account needed to try)
1. Go to https://app.netlify.com/drop on a computer.
2. Drag this whole folder onto the page.
3. Netlify gives you a URL like `https://something.netlify.app`.
4. Open that URL in Chrome on your Pixel.
5. Chrome menu (⋮) → **Install app** (or **Add to Home screen**).

### Option B — GitHub Pages (permanent, free)
1. Create a free GitHub account and a new repository.
2. Upload the four files in this folder.
3. Settings → Pages → deploy from the main branch.
4. Open the Pages URL in Chrome on your phone and install as above.

### Option C — just try it
Open `index.html` in any browser. Everything works except
installing and offline mode.

## Notes

- Data is stored in the browser on your phone. If you clear Chrome's
  site data, it's gone — use **Data → Export backup** now and then.
- Updating the app later: replace the files on your host; the
  installed app picks up the new version automatically.
