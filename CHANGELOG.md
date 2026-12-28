# v0.2.4-dev — dependency compatibility (2026-12-28)

- Pin SzczepanLeon's wmbus component to `ef88cd2fa514776ef7b3be79f8be6426164684ea` to fix `format_hex` missing in ESPHome 2026.11+ (upstream single-file fix).
- No changes to CC1101 pins, IZAR decoder or meter preferences.
- Verify via ESPHome Clean Build Files followed by Install.

# v0.2.4-dev

- Add per-slot Decode Error text entity for 10 slots (`OK`, `UNASSIGNED`, `WAITING_FOR_TELEGRAM`, `STALE` or actual PRIOS error).
- Update CI expected YAML counts to 150 (compact) and check for per-slot diagnostic consistency.
- Document troubleshooting when Home Assistant lists only a handful of the firmware's static entities.
- This does not itself resolve Home Assistant Native API entity discovery; test HA integration reload and built-in ESPHome web UI.

# v0.2.3-dev

- Wi-Fi-only reset preserving meter assignments and full factory NVS reset.
- Typed confirmations and delayed reboot after HTTP response.
- Explicit admin credentials for custom panel routes; resets disabled without credentials.
- Host-only checks; hardware validation pending.

# v0.2.2-dev

- Add Alarm Details as a dedicated text sensor for all ten slots, exposing all 11 PRIOS alarm bits and general alarms.
- Add Stale and Leak Alarm binary sensors, Flow (estimated) L/h, and retain Radio/Printed ID text sensors.
- Correct /selectro slot dropdown resetting to Slot 1 on telemetry refresh.
- Add regression tests for flow, slot selection, and alarm text.

# v0.2.0-dev

- SAP printed number extracted from telegram; manual binding by printed number when observed.
- 10 persistent runtime slots and 40 discovered meters.
- Native API compact and optional full-flag profiles.
- PRIOS per-meter optional key, key-clear operation.
- Flag received Diehl frames as handled (success of PRIOS decryption independently tracked).
- Pinned external radio component version.
- Factory AP-first YAML; explicit warning about saved WiFi NVS.
- Host regression for captured frames / alarm status / printed ID.
