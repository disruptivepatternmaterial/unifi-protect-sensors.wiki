# unifi-protect-sensors


A custom Home Assistant integration that exposes environmental and air-quality sensor data
from UniFi Protect (UFP-SENSE, USL-Environmental, UP-AirQuality) as native HA entities,
updating in real time via the Protect WebSocket event stream.

## Why This Integration?

The official [UniFi Protect integration](https://www.home-assistant.io/integrations/unifiprotect/)
focuses on cameras, doorbells, and NVR management. Sensor devices (temperature, humidity,
air quality, leak, tamper) are supported but the sensor-specific data — particularly air
quality readings — is not always fully surfaced.

## Documentation

- [[CHANGELOG|CHANGELOG]]
- [[ENTITIES|ENTITIES]]
- [[PAYLOAD_GUIDE|PAYLOAD_GUIDE]]
- [[TESTING|TESTING]]

_Published from `docs/` in the main repo. Edit there, not here._
