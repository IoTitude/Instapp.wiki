# Data specification

Data that is stored on BaasBox and it's noSQL OrientDB. The data is split into collections and documents. The storage format is JSON.

## Metering unit JSON format

```json
{
  "mac": "the-mac-address",
  "hash": "hash-for-kaa",
  "installer": "name-of-installer",
  "installation-date": "date-of-installation",
  "address": "location-of-installation",
  "location": {
    "long": "longitude",
    "lat": "latitude"
  },
  "sensor-height": 0,
  "enabled": false,
  "status": 1,
  "sw-version": "version-of-currents-software",
  "sensors": {

  }
}
```

* `sensor-height` in millimeters. Entered on installation.
* `enabled` is the metering unit enabled for reading
* `status` metering unit status; running, battery low, etc...
* `sensors` list of sensors used by the KaMU
