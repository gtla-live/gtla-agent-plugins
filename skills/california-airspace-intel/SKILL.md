---
name: california-airspace-intel
description: >-
  Monitor 58-county California airspace operations using GTLA Signals MCP tools:
  active Southern California helicopter holds, moving freeway pursuit corridors,
  wildfire air-tanker response latency, statewide aerial firefighting drawdown,
  insurer wildfire portfolio exposure, utility powerline fault patrols, and
  fixed-wing surveillance or firefighting aircraft. Use when the user asks what
  is flying overhead, checks wildfire aerial coverage, evaluates site risk, or
  requests a pilot onboarding brief.
---

# California 58-County Airspace Intelligence

Query real-time and baseline California airspace operations across law enforcement, fire, utility, and fixed-wing aviation using the `gtla-airspace-signals` MCP server.

## Tool Routing

- **Regional overview:** Call `get_socal_active_events` (filterable by `types`, `counties`, `minSeverity`, `includeImpactPolygon`, `includeVerificationPacket`).
- **Site-specific operational risk:** Call `check_location_airspace_risk` with `lat`, `lon`, `radiusKm`, `includeBaseline`, and `includeImpactPolygon`.
- **Active freeway pursuits:** Call `get_active_pursuit_corridors` with `horizonMin`, `corridorHalfWidthKm`, `includeChpDispatchesAhead`, and `includeCaltransCorridor`.
- **Wildfire initial-attack latency:** Call `get_wildfire_response_latency` (`county`, `status`, `onlyRedFlag`, `limit`, `includeBaseCatalog`).
- **Statewide firefighting resource drawdown:** Call `get_statewide_fire_resource_saturation` (`region`, `includeActiveIncidents`, `includeBaseCatalog`).
- **Insurer / enterprise wildfire portfolio exposure (up to 25 properties):** Call `assess_wildfire_portfolio_exposure` (`properties`, `includeNearestBases`, `includeUtilityContext`).
- **Electric utility powerline patrols:** Call `get_utility_powerline_patrols` (`patternModes`, `minSeverity`, `onlyRedFlag`, `onlyWithOutage`, `includeImpactPolygon`).
- **Fixed-wing fire, survey, and agency aircraft:** Call `get_fixed_wing_activity` (`missions`, `counties`, `minSeverity`, `includeImpactPolygon`).
- **Neighborhood dwell baseline:** Call `get_area_baseline` (`areaSlug`, `agencyKey`).
- **Pilot onboarding summary:** Call `prepare_pilot_request` (`organization`, `useCase`, `targetCorridor`) when a team wants to scope a 30-day live pilot.

## Reporting Standards

- Lead with plain-English takeaways ("what is happening on the ground or in the air right now") before diving into coordinates, tail numbers, or GeoJSON polygons.
- Name the agency or call sign first (`LAPD Air Support`, `CAL FIRE`, `LAFD Air Ops`), keeping the N-number secondary.
- Clearly label `feedMode` (`evaluation_sandbox` vs. `live`). If the user needs live commercial telemetry, webhooks, or higher limits, link them to `https://gtla.live/signals` or `signals@gtla.live`.
