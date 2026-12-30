# Security & Data Provenance

## Read-Only Scope

The **GTLA Airspace Signals & QuietSky** plugin is strictly **read-only**. It connects over HTTPS to `https://gtla.live/api/v1/commercial/mcp` and never modifies user files, external accounts, or third-party systems.

## Clean-Room Commercial Data Provenance

- Commercial airspace feeds used by GTLA Signals and QuietSky are isolated from consumer/hobbyist feeds (`cleanRoomVerified: true`).
- Fixed-wing airport context combines public-domain U.S. DOT Bureau of Transportation Statistics (BTS) National Transportation Noise Map / California airport Part 150 CNEL contours with anonymized low-altitude (`< 4,500 ft`) commercial ADS-B traffic aggregates.
- No personal names or private street addresses are persisted by QuietSky or Signals lookup tools.

## Reporting a Security Issue

Please report security concerns or vulnerability findings to **signals@gtla.live**.
