# MMBC Home Assistant Add-on

This is the official Home Assistant add-on for **MMBC (Multiple Marstek Battery Controller)** — a flexible controller for managing multiple Marstek Venus batteries based on smart meter data, MQTT integration, and Modbus TCP communication.

## 📦 Features

- Control multiple Marstek Venus batteries
- Uses a HomeWizard P1 meter for grid monitoring
- MQTT support for Home Assistant Energy Dashboard integration
- Supports cumulative charge/discharge stats and HA discovery
- Fully configurable via Home Assistant add-on UI

---

## 🔧 Configuration

The add-on is configured through the Home Assistant UI under **Settings > Add-ons > MMBC**.

### Options

| Option                   | Required | Description |
|--------------------------|----------|-------------|
| `BATTERY_1_IP`           | Yes | IP of the first battery |
| `BATTERY_1_ADDRESS`      | Yes | Modbus address (usually `1`) |
| `BATTERY_1_PORT`         | Yes | Modbus TCP port (default `502`) |
| `BATTERY_2_*`, `BATTERY_3_*` | No | Second and third battery; leave the IP empty when not used |
| `P1_HOST`                | No | URL of the HomeWizard P1 meter (e.g. `http://192.168.1.50`) |
| `MQTT_HOST`              | No | MQTT broker (default `localhost`) |
| `MQTT_PORT`              | No | MQTT port (default `1883`) |
| `MQTT_USERNAME`, `MQTT_PASSWORD` | No | MQTT credentials |
| `MQTT_TOPIC_PREFIX`      | No | Prefix for MQTT topics (default `mmbc/virtual`) |
| `MQTT_HA_DISCOVERY`      | Yes | Publish Home Assistant MQTT discovery |
| `SELF_CONTROL_AVAILABLE` | Yes | Offer the Selfcontrol mode; turn off if your batteries do not support releasing Modbus control |
| `GRID_MAX_IMPORT_WATTS`  | No | Cap grid import while charging (capacity tariff). Empty = no limit |
| `EVCC_HOST`              | No | EVCC URL (e.g. `http://192.168.1.60:7070`); enables the Evcc battery mode |
| `EVCC_BATTERY_NAME`      | No | EVCC battery to follow, by name or title. Empty = first controllable battery |
| `EVCC_POLL_SECONDS`      | No | How often EVCC is polled (default `30`) |

See the [MMBC README](https://github.com/vmangelschots/MMBC#readme) for how the modes, the grid import limit and EVCC mode work, and for all MQTT topics.

## 🔢 Versions

The add-on version is the MMBC version it runs: Home Assistant pulls `ghcr.io/vmangelschots/mmbc:<version>`. To update, release MMBC first (tag `vX.Y.Z`), wait for the image to be published, then set `version` in `mmbc/config.yaml` to `X.Y.Z` and add an entry to `mmbc/CHANGELOG.md`.
