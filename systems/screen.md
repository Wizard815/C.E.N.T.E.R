# S.C.R.E.E.N

**System Control Readout for Engine, Environment and Navigation.** An
ESP32-S3 touchscreen in the truck's dash, brother to D.A.S.H.

- **Repo:** [Wizard815/S.C.R.E.E.N](https://github.com/Wizard815/S.C.R.E.E.N) (clone folder `s.c.r.e.e.n`)
- **Runs on:** an ESP32-S3 touchscreen in the dash, on the truck Wi-Fi
- **Status:** partly built as of 2026-12-03: design docs, and the Ask FAITH core with host tests. No board bought, nothing run on hardware

## What it would do

- Show sensors, OBD2 and codes, fob buttons, cooler, camera alerts, LTE data
  and batteries from truckd.
- Open on a **Guide page** like a quick adventure guide (next stop, daylight,
  weather, water, fuel, heads-ups), tech pages behind it.
- Share DASH's look: warm dark with gold.
- **FAITH tab** and an "Ask FAITH" mic: FAITH reads only, never starts or
  unlocks anything.
- **Voice:** the S3 can be a voice satellite; speech goes home to Argos, or to
  the phone's offline brain.

## Talks to

| Who | Why | How |
|---|---|---|
| [A.T.L.A.S](atlas.md) truckd | all truck data and controls | truckd API, owner token (same as DASH) |
| [F.A.I.T.H](faith.md) | Ask FAITH tab | through truckd `POST /api/ask`; truckd holds the FAITH token, the screen never does |
| [D.A.S.H](dash.md) | shares the `dash_core` C++ library | |

## Where to read more

[S.C.R.E.E.N README](https://github.com/Wizard815/S.C.R.E.E.N),
[docs/ask-faith.md](https://github.com/Wizard815/S.C.R.E.E.N/blob/main/docs/ask-faith.md),
[A.T.L.A.S docs/mods.md](https://github.com/Wizard815/A.T.L.A.S/blob/main/docs/mods.md),
[docs/system-map.md](https://github.com/Wizard815/A.T.L.A.S/blob/main/docs/system-map.md)
