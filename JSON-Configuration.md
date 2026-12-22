## Configuration

Using the Homebridge Config UI is the easiest way to set up this plugin. However, if you wish to do things manually then you will need to add the following to your Homebridge `config.json`:

```json
{
  "name": "Econet Rheem",
  "email": "string",
  "password": "string",
  "devices": [
      {
        "type": "string",
        "serialNumber": "string",
        "ignore": "boolean",
        "featureAlert": "string",
        "featureEnergy": "boolean",
        "featureHealth": "boolean",
        "featureValve": "boolean",
        "deviceName": "string",
        "activeKey": "string",
      }
      ...
  ],
  "enableHistory": boolean
  "disableLogging": boolean,
  "debug": boolean,
  "saveMQTTData": boolean,
  "platform": "HomebridgeEconetRheem"
}
```
<br/>

| Variable | Required | Description |
| -------- | -------- | ----------- |
| `platform` | yes | Must be "HomebridgeEconetRheem" |
| `name` | yes | The name of the plugin to display in the logs |
| `email` | yes | Your Econet account email |
| `password` | yes | Your Econet account password |
| `devices` | no | See [Device Features](#device-features) below |
| `enableHistory` | no | See [Eve App Support](https://github.com/mpatfield/homebridge-econet-rheem/wiki/Eve-App-Support) for more info |
| `disableLogging` | no | If true, logging will be reduced to errors and warnings only |
| `debug` | no | If true, the plugin will produce lots of additional logging for debugging purposes |

## Device Features

| Variable | Required | Description |
| -------- | -------- | ----------- |
| `type` | no | One of `HVAC` (thermostat), `WH_ELECTRIC_TANK`, `WH_HEAT_PUMP` (default), `WH_TANKLESS` |
| `serialNumber` | yes | See instructions for fetching [here](https://github.com/mpatfield/homebridge-econet-rheem/wiki/Advanced-Setup) |
| `ignore` | no | If true, the device will be completely removed from HomeKit / Apple Home |
| `featureAlert` | no | Sensor to attach for water heater alerts, one of `ContactSensor`, `LeakSensor`, `MotionSensor`, `OccupancySensor` |
| `featureEnergy` | no | If true, display Total Consumption in the [Eve app](https://github.com/mpatfield/homebridge-econet-rheem/wiki/Eve-App-Support) |
| `featureHealth` | no | If true, display Element Health and/or Compressor Health in the [Eve app](https://github.com/mpatfield/homebridge-econet-rheem/wiki/Eve-App-Support) |
| `featureValve` | no | If true, attach a contact sensor that mirrors the shut-off valve's open/closed state |
| `deviceName` | no | See [Advanced Setup for Water Heaters](https://github.com/mpatfield/homebridge-econet-rheem/wiki/Advanced-Setup#advanced-setup-for-water-heaters) |
| `activeKey` | no | See [Advanced Setup for Water Heaters](https://github.com/mpatfield/homebridge-econet-rheem/wiki/Advanced-Setup#advanced-setup-for-water-heaters) |