# Changelog

## 2.1.0

Runs MMBC 2.1.0. See the [MMBC changelog](https://github.com/vmangelschots/MMBC/blob/main/CHANGELOG.md) for all changes.

- New options: `SELF_CONTROL_AVAILABLE`, `GRID_MAX_IMPORT_WATTS` (capacity tariff) and `EVCC_HOST`, `EVCC_BATTERY_NAME`, `EVCC_POLL_SECONDS` (Evcc mode).
- `MQTT_HA_DISCOVERY` is honoured; it used to be always on.
- `MQTT_PASSWORD` is hidden in the UI.
- Removed `INTERVAL_SECONDS`, which had no effect.
