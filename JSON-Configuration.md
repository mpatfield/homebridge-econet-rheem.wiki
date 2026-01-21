## Configuration

Using the Homebridge Config UI is the easiest way to set up this plugin. However, if you wish to do things manually then you will need to add the following to your Homebridge `config.json`:

```json
{
  "name": "Econet Rheem",
  "email": "string",
  "password": "string",
  "devices": [
      {
          "serialNumber": "string",
          "deviceName": "string",
          "activeKey": "string"
      }
      ...
  ],
  "disableLogging": boolean,
  "debug": boolean,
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
| `devices` | no | See [Device Details](https://github.com/mpatfield/homebridge-econet-rheem/wiki/Device-Details) for more info |
| `disableLogging` | no | If true, logging will be reduced to errors and warnings only |
| `debug` | no | If true, the plugin will produce lots of additional logging for debugging purposes |