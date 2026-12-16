# The MTT Project

A tournament poker study tool: a daily drill agenda, a hand log, and a library of
GTO Wizard drills ready to import.

Live site: enable GitHub Pages on this repo (Settings → Pages → Deploy from a
branch → `main` / `root`), then open the URL it gives you.

## What it does

**Today** builds the session for you. It reads the weekday, follows a Monday to
Sunday rotation, and fills five blocks — warm-up 40 hands, Core A 70, Core B 60,
cool-down 30, and a 20 minute review — with specific spots drawn from whichever
level you are working through. Tick blocks off as you go.

**Log a hand** records hands from a guided form and computes the exact
arithmetic: equity needed to call, minimum defence frequency, the fold frequency
a bluff of that size needs, stack-to-pot ratio, and a bounty-adjusted price for
progressive knockouts. Those figures are computed, not estimated.

**Leaks** aggregates every logged hand by pattern, by tournament stage and by
drill group, and names the mistake that repeats most.

**Spots** is the full checklist of 123 drill spots across five levels, each
cross-referenced to a page of the accompanying booklet.

**GTO Wizard** holds 59 generated drills. Each one copies as a JSON code you
paste into GTO Wizard's drill importer, or opens directly in the trainer with
its settings already applied.

## Your data

Everything is stored in this browser, on this device, using `localStorage`. It
survives closing the app and restarting the phone. It does **not** travel to
another device, and clearing your browsing data erases it.

Use **Download a backup** on the Today tab to export a JSON file, and **Restore
from a backup** to merge one back in. Restoring never overwrites what is already
there; it merges alongside it.

If you want real cross-device sync, this needs a backend. The storage layer is
isolated behind `push()`, `saveProgress()`, `saveDay()` and `saveHand()`, so
swapping `localStorage` for Supabase or Firebase touches only those functions.

## Installing it on a phone

Open the site, then:

- **iPhone:** Share → Add to Home Screen
- **Android:** ⋮ menu → Add to Home screen, or Install app

It ships a web app manifest and a service worker, so it installs with its own
icon, opens without browser chrome, and keeps working with no signal.

## Files

| File | What it is |
| --- | --- |
| `index.html` | The whole app. No build step, no dependencies. |
| `manifest.webmanifest` | Makes it installable. |
| `sw.js` | Offline cache. Bump `CACHE` whenever `index.html` changes. |
| `icon-*.png` | App icons. |

## A note on the drill codes

The 59 drills were generated from an exported GTO Wizard drill, so each carries
the same 72 settings a working drill does. They use the `MTTGeneral_8m` format,
which means eight-handed chip-EV spots. ICM drills are not included: selecting a
tournament-stage solution needs a `gametype` string that encodes a specific
payout structure, and those were not guessable.

If a shallow drill loads with nothing to play, open its settings and clear the
average-stack filter.
