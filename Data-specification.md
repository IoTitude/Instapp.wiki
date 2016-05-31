# Data specification

Data that is stored on BaasBox. The data is split into collections and documents. The storage format is JSON.

## Metering unit JSON format

```JSON
{
  "mac": "the-mac-address",
  "installer": "name-of-installer",
  "installation-date": "date-of-installation",
  "address": "location-of-installation",
  "long": "longitude",
  "lat": "latitude",
  "sensor-height": "hight-of-installed-sensor-from-the-ground"
}
```
