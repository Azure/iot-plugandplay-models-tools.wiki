# The Index file
The publishing location of the Public Device Model Repository [https://devicemodels.azure.com](https://devicemodels.azure.com) will contain an `index.json` file at the root with a JSON map, indexed by `@id` of all the interfaces available in the master branch at the time of publishing.

## File Format

```json
{
  "dtmi:com:example:TemperatureController;1": {
    "displayName": "Temperature Controller",
    "description": "Device with two thermostats and remote reboot."
  },
  "dtmi:com:example:Thermostat;1": {
    "displayName": "Thermostat",
  }
}
``` 

full sample: https://github.com/rido-min/iot-plugandplay-models/blob/feat/index/index.json

> Note: `displayName` and `description` are optional, if not available in the source interface they wont be available, instead of being assigned to `null`. 

## Client expectations

DMR clients should not make any assumptions about this file, if found, it can be used to improve developer experiences to provide intellisense based on DTMIs and their descriptions. 

