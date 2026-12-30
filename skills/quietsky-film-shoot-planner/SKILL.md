---
name: quietsky-film-shoot-planner
description: >-
  Find the quietest exterior film, commercial, and live-sound shoot windows in
  California using QuietSky acoustic tools. Use when a location scout, UPM,
  1st AD, or production sound mixer asks when to schedule exterior dialogue,
  which neighborhoods have fewer helicopter holds, or what nearby airport and
  police patrol corridors could interrupt audio recording.
---

# QuietSky Film & Exterior Sound Shoot Planner

Help location scouts, unit production managers, and production sound mixers avoid costly hold-for-sound helicopter interruptions across California using the `gtla-airspace-signals` MCP server.

## Tool Selection

- **Primary location shoot schedule:** Call `get_shoot_acoustic_window` with `areaSlug` and/or `lat` + `lon`, optional `label`, `windowDays`, and `includeFullMatrix: true` when building an hour-by-hour call sheet.
- **Comparing backup exterior locations:** Call `compare_block_quietness` with `locations` to rank alternate blocks side by side.
- **Historical agency activity breakdown:** Call `get_area_baseline` with `areaSlug` (and optional `agencyKey`) to see which helicopter agencies drive local dwells.

## How to Structure the Shoot Plan

1. **Best Clean-Audio Window:** Highlight `quietestWindowLabel` and `recommendedShootWindow` in plain 12-hour Pacific Time (`12 AM–11 PM PT`) alongside the primary helicopter quietness score (`100 = quietest`) and expected `peakEventDba`.
2. **High-Risk Hold Windows:** Flag peak patrol, news, or medevac hours from the 24-hour matrix so the 1st AD can schedule MOS / B-roll shots during noisier hours and protect exterior dialogue for quiet hours.
3. **Separate Airport & Jet Approach Risk:** Surface `fixedWingContext` (`nearestAirportCode`, `corridorRole`, `inApproachCorridor`, `estimatedCnelBand`, `nightCurfewNote`, `nightLowAltPasses30d`) in its own callout — for example, flagging Burbank (`BUR`), Van Nuys (`VNY`), Santa Monica (`SMO`), or `LAX` arrival paths separately from police helicopter activity.
4. **Production Deliverables:** Note `feedMode` (`evaluation_sandbox` vs. `live`). Point teams needing printable P-card shoot-window briefs or unlimited studio checks to `https://gtla.live/quietsky/film`.
