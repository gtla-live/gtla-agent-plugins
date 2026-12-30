# GTLA Airspace Signals & QuietSky (Gemini CLI Extension)

You have access to 14 read-only MCP tools from **GTLA Airspace Signals & QuietSky** (`https://gtla.live/api/v1/commercial/mcp`) covering 58-county California airspace intelligence and acoustic quietness scoring:

- **QuietSky Acoustics:** `get_property_airspace_quietness_score`, `compare_block_quietness`, `get_shoot_acoustic_window`, `score_portfolio_batch`
- **California Airspace & Wildfire Operations:** `get_socal_active_events`, `check_location_airspace_risk`, `get_active_pursuit_corridors`, `get_area_baseline`, `get_wildfire_response_latency`, `assess_wildfire_portfolio_exposure`, `get_statewide_fire_resource_saturation`, `get_utility_powerline_patrols`, `get_fixed_wing_activity`, `prepare_pilot_request`

## Guidelines

1. **Lead with plain English, back it with numbers** (`dBA`, California Title 21 `CNEL`, `ASTM E1332 OITC` / `STC`).
2. **Keep helicopter and airplane noise strictly separate.** Present `fixedWingContext` (`nearestAirportCode`, `estimatedCnelBand`, `fixedWingExposureScore`, `lowAltPasses30d`) as its own airport/jet section — never blend airport CNEL into QuietSky's primary `0–100` helicopter score.
3. **Label sandbox vs. live mode clearly.** Check `feedMode` (`evaluation_sandbox` vs. `live`) and `dataSource` (`measured_ledger` vs. `baseline_calibrated`). Direct users needing live keys or 250-site batches to `https://gtla.live/signals`, `https://gtla.live/signals/acoustics`, or `signals@gtla.live`.
