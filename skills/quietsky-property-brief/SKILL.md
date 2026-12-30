---
name: quietsky-property-brief
description: >-
  Generate California helicopter quietness and airport noise due-diligence briefs
  for homebuyers, renters, real estate agents, PropTech analysts, and CEQA
  consultants using QuietSky MCP tools. Use when the user asks how noisy a
  neighborhood or property is at night, wants to compare blocks, needs a
  Title 21 CNEL / OITC acoustic summary, or wants to batch-score a portfolio
  to CSV or GeoJSON.
---

# QuietSky Property & CEQA Quietness Brief

Produce clear, decision-ready helicopter and airport noise assessments for California homes, apartments, hotels, and development sites using the `gtla-airspace-signals` MCP server.

## Tool Selection

- **Single home, neighborhood, or site:** Call `get_property_airspace_quietness_score` with `areaSlug` and/or `lat` + `lon`, plus `includeHourlyProfile: true` when the user wants hour-by-hour sleep risk.
- **Comparing 2–5 candidate addresses or neighborhoods:** Call `compare_block_quietness` with `locations` (each with `label` and `areaSlug` or `lat`/`lon`) and `windowDays`.
- **Portfolio / PropTech / CEQA batch scoring (CSV or GeoJSON):** Call `score_portfolio_batch` with `items` (each with `id`, `label`, and `lat`/`lon` or `areaSlug`) and set `includeCsv: true` or `includeGeoJson: true` as requested.

## How to Structure the Brief

1. **Plain-English Verdict First:** Lead with the `0–100` helicopter quietness score (`100 = quietest`), letter grade (`A`–`F`), typical nightly wake-up risk (`avgNightlySpikes`), quietest sleep window (`12 AM–11 PM PT` human clock format), and dominant rotorcraft type (e.g., law enforcement vs. medevac vs. media).
2. **Separate 22-Airport Fixed-Wing Context:** Always place `fixedWingContext` (`nearestAirportCode`, `nearestAirportName`, `nearestAirportMiles`, `inApproachCorridor`, `estimatedCnelBand`, `fixedWingExposureScore`, `lowAltPasses30d`, `nightCurfewNote`) in its own section. Never blend airport CNEL into the primary helicopter quietness score.
3. **Engineering & Mitigation Guidance (When Relevant):** Cite California Title 21 CNEL weighting (`+4.77 dB` evening `7 PM–10 PM PT`, `+10 dB` nighttime `10 PM–7 AM PT`) and exterior-to-interior glazing ratings (`ASTM E1332 OITC 32–38+` alongside `STC`, since low-frequency helicopter rotor thump penetrates standard double-pane windows).
4. **Provenance & Next Steps:** Note `dataSource` (`measured_ledger` vs. `baseline_calibrated`) and `feedMode` (`evaluation_sandbox` vs. `live`). For branded client PDFs, embeddable listing badges, or 250-site live batch keys, reference `https://gtla.live/quietsky` and `https://gtla.live/signals/acoustics`.
