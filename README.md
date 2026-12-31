# GTLA Airspace Signals & QuietSky — Multi-Agent Plugin Pack

Official multi-client plugin & extension repository for **GTLA Airspace Signals & QuietSky** (**GTLA Productions, Inc.**), delivering **14 read-only California airspace and helicopter/airport noise MCP tools** over hosted Streamable HTTP (`https://gtla.live/api/v1/commercial/mcp`) with **zero local install and zero-signup sandbox access**.

> Looking for the dedicated Google Antigravity plugin? Use [gtla-live/gtla-antigravity-plugin](https://github.com/gtla-live/gtla-antigravity-plugin).

## Install in Seconds

### Claude Code
```text
/plugin marketplace add gtla-live/gtla-agent-plugins
/plugin install gtla-airspace-signals
```

### Gemini CLI
```bash
gemini extensions install https://github.com/gtla-live/gtla-agent-plugins
```

### Cursor
Install from the **Cursor Marketplace** (pending review) or add `https://gtla.live/api/v1/commercial/mcp` to `~/.cursor/mcp.json` (rules in `.cursor/rules/gtla-airspace-signals.mdc` + 3 skills in `skills/`).

### VS Code & GitHub Copilot
Copy `.vscode/mcp.json` into your workspace (or search **`live.gtla/gtla-airspace-intel`** via the Official MCP Registry / MCP Gallery).

### Google Antigravity
```bash
agy plugin install https://github.com/gtla-live/gtla-antigravity-plugin
```

## What's Inside (v1.2.0)

- **14 Read-Only Hosted MCP Tools (`https://gtla.live/api/v1/commercial/mcp`):**
  - **QuietSky Acoustics (4):** `get_property_airspace_quietness_score`, `compare_block_quietness`, `get_shoot_acoustic_window`, `score_portfolio_batch` (California Title 21 CNEL helicopter scores, CSV/GeoJSON batch exports, plus separate 22-airport California BTS/Part 150 & `< 4,500 ft` commercial ADS-B fixed-wing context).
  - **58-County California Airspace & Wildfire Intel (10):** `get_socal_active_events`, `check_location_airspace_risk`, `get_active_pursuit_corridors`, `get_area_baseline`, `get_wildfire_response_latency`, `assess_wildfire_portfolio_exposure`, `get_statewide_fire_resource_saturation`, `get_utility_powerline_patrols`, `get_fixed_wing_activity`, `prepare_pilot_request`.
- **3 Cross-Client Agent Skills (`skills/`):**
  - `quietsky-property-brief` — Homebuyer, realtor, PropTech & CEQA due diligence
  - `quietsky-film-shoot-planner` — Exterior night-shoot quiet windows & hold-risk call sheets
  - `california-airspace-intel` — Live SoCal holds, pursuits, wildfire latency, insurer portfolio exposure & utility patrols

## Copy-Paste Vertical Prompt Recipes (v1.2.0 · 14 Tools)

1. **LA28 eVTOL & CEQA Vertiport Siting (`compare_block_quietness`, `score_portfolio_batch`)** — Hawthorne `KHHR` vs. Inglewood `SoFi` vs. Downtown `L.A. LIVE`:
   > *"Use `compare_block_quietness` and `score_portfolio_batch` (with `includeGeoJson: true` and `includeCsv: true`) to benchmark Hawthorne Airport (`KHHR`, `33.9228, -118.3352`), Inglewood `SoFi` (`33.9535, -118.3390`), and Downtown `L.A. LIVE` (`34.0430, -118.2673`) for LA28 eVTOL and FAA eIPP vertiport siting. Report each site's California Title 21 CNEL helicopter quietness score, late-night (`22:00–07:00 PT`) pass burden, dominant rotorcraft approach bearing, and strictly separate 22-airport Part 150 fixed-wing exposure."*

2. **FilmLA Low-Impact & Exterior Dialogue Scheduling (`get_shoot_acoustic_window`)** — Studio City / Burbank / Culver City 3-hour quiet windows & boom-null bearings:
   > *"Call `get_shoot_acoustic_window` for `studio-city`, `burbank`, and `culver-city` to plan a FilmLA Low-Impact exterior dialogue shoot. Return the optimal 3-hour quietest dialogue window, the 3 peak-traffic hours to hold exterior rolling, the 8-sector dominant helicopter approach bearing for boom-mic null placement and facade OITC/STC glazing, and separate Burbank (`KBUR`) / Santa Monica (`KSMO`) / LAX fixed-wing corridor context."*

3. **California Real-Estate Noise Disclosure & PropTech Batch Scoring (`get_property_airspace_quietness_score`, `score_portfolio_batch`)** — Title 21 night helicopter passes + separated 22-airport Part 150 CNEL:
   > *"Prepare a California residential Material-Fact airspace noise disclosure brief for `sherman-oaks`, `beverly-hills`, and `manhattan-beach` using `get_property_airspace_quietness_score` and `score_portfolio_batch` (`includeCsv: true`). Separate 0-to-100 California Title 21 night helicopter orbit frequency and 8-class public-safety/news operator mix (zero private PII) from 22-airport U.S. DOT BTS / Part 150 fixed-wing CNEL bands."*

4. **California Wildfire Insurer & FAIR Plan Diligence (`assess_wildfire_portfolio_exposure`, `get_wildfire_response_latency`, `get_statewide_fire_resource_saturation`)** — 21 tanker bases, initial-attack stopwatches, and utility pole-fault hovers:
   > *"Run a CDI Order 2026-3 and California FAIR Plan aerial wildfire underwriting review for Malibu (`34.0350, -118.6950`, ZIP `90265`), Altadena (`34.1900, -118.1310`, ZIP `91001`), and Santa Rosa (`38.4580, -122.6850`, ZIP `95404`). Call `assess_wildfire_portfolio_exposure` against all 21 California air tanker and Firehawk bases, pair with `get_wildfire_response_latency` initial-attack stopwatches and `get_statewide_fire_resource_saturation` drawdown levels, and check nearby utility pole-fault hovers under Red Flag or Cal OES outage conditions."*

## Links & Support

- **Docs:** [gtla.live/signals/docs](https://gtla.live/signals/docs)
- **QuietSky Observatory:** [gtla.live/quietsky](https://gtla.live/quietsky) · [gtla.live/signals/acoustics](https://gtla.live/signals/acoustics)
- **npm & Official MCP Registry:** `@gtla/mcp-server@1.2.0` · `live.gtla/gtla-airspace-intel@1.2.0`
- **Contact:** `signals@gtla.live` · **License:** MIT (`GTLA Productions, Inc.`)
