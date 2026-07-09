# ENGR 321 Drone Delivery APP (Demo)

A single-file web app prototype for Project 1: **Drone Delivery APP Design**. Simulates the delivery flow described in the project description — dispatch, in-transit tracking, drop-zone arrival, proof-of-delivery confirmation, and emergency abort/return-to-base — with a delivery log.

## What it demonstrates (maps to Project 1 Part 2 expectations)

- **New tab** — order intake: recipient, delivery address/drop-zone, package weight, drop-off notes.
- **Track tab** — simulated live map with an animated drone icon moving from depot to destination, status pill (Dispatched → In-Transit → Arriving → Delivered/Aborted), simulated ETA.
- Arrival triggers a **proof-of-delivery code** the recipient would confirm, or an **Emergency Abort → Return to Base** button at any point.
- **Log tab** — history of past deliveries (recipient, address, status, timestamp, code), stored in the browser via `localStorage`.

This is a UI/interaction prototype, not connected to a real drone or mapping API — the flight path and tracking are simulated for demo purposes, matching the scope of a Project 1 prototype.

## Run it locally

Just open `index.html` in any browser — no build step, no dependencies.

## Host it (so it works like an installed app on a phone)

1. Push this repo to GitHub (see below).
2. In the repo, go to **Settings → Pages**, set Source to the `main` branch, root folder.
3. GitHub will publish it at `https://<your-username>.github.io/ENGR321-Drone-Delivery-APP/`.
4. On a phone, open that URL and use **Add to Home Screen** (iOS Safari: Share → Add to Home Screen; Android Chrome: ⋮ menu → Add to Home screen) to get an app-like icon.

## Pushing this code to your GitHub repo

I wasn't able to push directly to `https://github.com/lizqz716/ENGR321-Drone-Delivery-APP` from this session (no GitHub access configured here). To publish it yourself:

```bash
git clone https://github.com/lizqz716/ENGR321-Drone-Delivery-APP.git
cd ENGR321-Drone-Delivery-APP
# copy index.html and this README.md into this folder
git add .
git commit -m "Add drone delivery app demo"
git push
```

If the repo is empty, `git clone` will just give you an empty folder — that's fine, drop the files in and push as above.
