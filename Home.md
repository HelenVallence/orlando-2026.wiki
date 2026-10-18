# Orlando 2026 Web App Wiki

This wiki explains how to maintain the **Orlando 2026** GitHub Pages / PWA without needing to rewrite the app each time.

## Quick links

- [[Updating Trip Data]] — change park days, dates, tickets or flights
- [[Deploying Updates]] — commit changes and refresh the live site
- [[In App Editing]] — quick edits saved only on one device
- [[Troubleshooting]] — stale data, caching and rollback tips
- [[Security and Tickets]] — what should and should not be stored in GitHub

## Current trip

- **Dates:** 24 October – 5 November 2026
- **Nights:** 12
- **Hotel:** Coco Key Hotel & Water Park Resort

### Current itinerary

- 24 Oct — Arrival + Coco Key / I-Drive
- 25 Oct — Costume shopping + easy I-Drive day
- 26 Oct — Animal Kingdom
- 27 Oct — EPCOT
- 28 Oct — Easy day / pool / Disney Springs / Cirque De Soleil
- 29 Oct — Mickey's Not-So-Scary Halloween Party
- 30 Oct — Magic Kingdom
- 31 Oct — Old Town Kissimmee Halloween
- 1 Nov — Islands of Adventure
- 2 Nov — Kennedy Space Center
- 3 Nov — Universal Studios Florida
- 4 Nov — Epic Universe
- 5 Nov — Fly home

## Repository structure

The main files are:

- `index.html` — page structure
- `style.css` — appearance
- `app.js` — app behaviour
- `trip-data.js` — **the main file to edit for trip information**
- `manifest.json` — installable app settings
- `service-worker.js` — offline/cache behaviour
- `README.md` — repository instructions
- `icon-192.png` and `icon-512.png` — app icons

## The most important rule

For normal trip changes, edit **`trip-data.js` only**.

You usually do **not** need to edit `app.js`.

`trip-data.js` controls:

- start and end dates
- date text shown in the app
- number of nights
- itinerary
- ticket summary cards
- flights, seats and connection notes

Because v7 fetches `trip-data.js` fresh while online, normal data-only changes do **not** require a service-worker cache version change.
