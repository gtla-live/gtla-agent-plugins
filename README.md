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

## Links & Support

- **Docs:** [gtla.live/signals/docs](https://gtla.live/signals/docs)
- **QuietSky Observatory:** [gtla.live/quietsky](https://gtla.live/quietsky) · [gtla.live/signals/acoustics](https://gtla.live/signals/acoustics)
- **npm & Official MCP Registry:** `@gtla/mcp-server@1.2.0` · `live.gtla/gtla-airspace-intel@1.2.0`
- **Contact:** `signals@gtla.live` · **License:** MIT (`GTLA Productions, Inc.`)
