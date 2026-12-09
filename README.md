# Hypertrophy GRIT

**Grow · Recover · Improve · Train**

A simple, efficient hypertrophy training and planning app.

**Free for all users — no subscriptions. No paywalls. Ever.**

No account and no cloud: your routines, training history and
measurements stay on your phone.

## What it does

- **Train:** a minimalist training screen with the planned day,
  per-set reps, weight and RPE, programmable rest breaks, a rest
  timer with ping and vibration, auto-advance between exercises,
  skippable warm-up and working sets, and guidance hidden behind
  each exercise's INFO button.
- **Programmable progression:** choose the rule per exercise —
  progress weight or reps on success, keep everything unchanged
  after a miss, or reduce after a chosen number of fails. AMRAP
  final sets can be programmed and recorded too.
- **Routines:** build your own, or start from 48 template routines
  across Beginner, Intermediate and Advanced sections. Mark one
  routine as your current routine and it is loaded when the app
  opens. Routines can be shared and imported with a preview first.
- **Exercise library:** 441 exercises in nine muscle groups, with
  sub-groups, also-trains information, muscle graphics, form cues
  and custom exercises.
- **Progress:** on-demand progress graphs, a training calendar,
  session history and correction of mistakenly recorded sessions,
  with progression recalculated from the corrected numbers.
- **Measurements and backup:** record body measurements, back up
  or restore your data, and use the reset/delete options in
  Settings when you want a fresh start.
- **AI help (optional):** copy a ready-made prompt to an AI such as
  Muse or Claude and import the routine it returns, or connect
  your own GPT, Claude or custom/MCP-compatible endpoint in
  Settings. Any API key you enter is stored only on your device.

## Install it on your phone with GitHub Pages

Hypertrophy GRIT is a PWA: it installs from Chrome and then works
offline like a normal app. It needs to be hosted over HTTPS.

1. Create a free account at <https://github.com> if you do not
   already have one.
2. Choose **+ → New repository**, name it `hypertrophy-grit`, set
   it to **Public**, and create the repository.
3. Choose **uploading an existing file** (or **Add file → Upload
   files**).
4. Unzip the app download, open the `hypertrophy-app` folder, and
   upload the five files inside it — `index.html`,
   `manifest.json`, `sw.js`, `icon.svg` and `README.md`. Upload
   the files themselves, not the folder.
5. Choose **Commit changes**.
6. Go to **Settings → Pages**. Under “Build and deployment”, set
   the source to **Deploy from a branch**, the branch to `main`,
   and the folder to `/ (root)`, then save.
7. Wait a minute and refresh the Pages screen. Your address will
   look like `https://YOUR-USERNAME.github.io/hypertrophy-grit/`.
8. Open that address in Chrome on your phone, then choose
   **⋮ menu → Install app**.

A public repository means anyone with the link can open the empty
app. Your training data is not in the repository and does not
leave your phone. Do not upload a backup file or an API key to
GitHub.

## Updating

When a new version is available, open the repository, choose
**Add file → Upload files**, upload the replacement files and
commit them. The installed app picks up the update when it next
opens; your training data stays on your phone.

## Data and backups

Data is stored in the browser on your phone. Clearing Chrome's
site data will remove it, so export a backup now and then from
the app's backup settings.

## Contact

Questions or feedback: <hypertrophy.grit@gmail.com>
