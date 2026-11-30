# Weekly Planner

A phone-first week planner you can install like an app. Plan each day in time windows, keep your load realistic, and protect time for the things you want to learn. No account, no server, no build step.

## Use it

Open the app in your phone's browser:

**https://shilevy.github.io/weekly-planner/**

You don't need to download or copy anything from this repository. Just open that address and install it.

- **Android (Chrome):** menu, then **Install app** (or **Add to Home screen**).
- **iPhone (Safari):** Share button, then **Add to Home Screen**. It must be Safari.

After installing, the app opens full-screen from its own icon.

## What it does

- Split each day into time windows (for example Deep work, Admin, Evening study) and plan tasks inside them, with real start and end times.
- See how full each window and day is, and get a warning when you overbook.
- Set weekly goals per subject and track a learning streak.
- Focus mode with a timer and a chime for one task at a time.
- Daily and weekly reviews. Missed tasks show in red and stay on their day.
- Optional calendar reminders: export your plan as an `.ics` file and import it into your phone's Calendar.

## Your data

Your plan is stored only in the browser on your own device (localStorage). It is never sent to a server, and nobody else can see it. Each device has its own plan.

- Use **Windows**, then **Download backup**, now and then. **Restore backup** moves a plan to another device.
- Clearing the browser's site data deletes the plan.

## Host your own copy (optional)

You only need this if you want your own address, for example to change the app.

1. Fork or copy this repository to your GitHub account (it must be public for GitHub Pages on a free plan).
2. In the repository, open **Settings**, then **Pages**, and deploy from branch `main`, folder `/ (root)`.
3. After a few minutes your app is at `https://<your-user>.github.io/<repo>/`.

Any static host with HTTPS works, for example Netlify.

## For the maintainer

- Files: `index.html` (the app), `manifest.webmanifest` (install info), `sw.js` (offline), `icons/`.
- After changing the app, upload the changed files, then change `V` in `sw.js` (for example `planner-v10`) and the `VERSION` number in `index.html` so installed copies refresh. The version is shown at the bottom of the app.
- GitHub Pages can take several minutes to publish, and a phone can keep showing the old copy until you fully close and reopen the app.
- Run locally: serve this folder with any static server on `localhost`. Service workers only run on localhost or HTTPS.

## Disclaimer

This app is provided as is, without warranty of any kind. Use it at your own risk. Back up your plan if it matters to you.
