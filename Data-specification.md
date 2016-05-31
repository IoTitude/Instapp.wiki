# Data specification

Data that is stored on BaasBox. The data is split into collections and documents. The storage format is JSON.

## Metering unit JSON format

```json
{
  "mac": "the-mac-address",
  "installer": "name-of-installer",
  "installation-date": "date-of-installation",
  "address": "location-of-installation",
  "location": {
    "long": "longitude",
    "lat": "latitude"
  },
  "sensor-height": 0,
  "enabled": false,
  "status": 1
}
```

* `sensor-height` in millimeters
* `enabled` is the metering unit enabled for reading
* `status` metering unit status; running, battery low, etc...