You can set up the features below per device.

To do this, you will need the `serialNumber` of the device. The easiest way to get this is by visiting [this site](https://mpatfield.github.io/homebridge-econet-rheem/serials.html). Enter your Econet username and password, and it'll give you a list of devices and serial numbers.

```json
{
  "name": "My Water Heater",
  "serial_number": "00-11-22-33-44-aa-bb-cc-dd" <-- THIS IS YOUR SERIAL NUMBER
}
```

Alternatively, you can find your serial number by setting `"debug": true` in your JSON config and searching for `serial_number` in the large `getLocations()` JSON response. If you have multiple devices, make sure you are getting the correct serial number.

### Features

| Feature | Description |
| ------- | ----------- |
| Remove from HomeKit | When enabled, the device will be ignored and not displayed in Apple Home |
| Alert Sensor | When enabled, water heater alerts will trigger a sensor of your choosing (leak, contact, occupancy, or motion) |
| Shut-Off Valve Sensor | When enabled, a contact sensor will be added to represent the valve's open/closed state |
| Health | When enabled, displays heating element and/or compressor health as a percentage in the [Eve](https://github.com/mpatfield/homebridge-econet-rheem/wiki/Eve-App-Support) app |
| Total Consumption | When enabled, displays total (lifetime) power usage in kWh in the [Eve](https://github.com/mpatfield/homebridge-econet-rheem/wiki/Eve-App-Support) app<br/>Not needed if `deviceName` and `activeKey` are provided (see below)

<br/>

### Advanced Setup for Water Heaters

By default, water heaters only receive the setpoint, but not the current temperature. While optional, providing "Device Name" and "Active Key" will give more accurate, real-time info, including `Current Temperature`, `Current Consumption` (watts), and `Temperature Δ`.

<br/>

This has only been confirmed to work on the following equipment, but should work with others:
* 2024 Heat Pump Water Heater (XE65T10HM00U0)

<br/>

⚠️ This feature WILL NOT work with these (discussion [here](https://github.com/mpatfield/homebridge-econet-rheem/issues/269#issuecomment-5220718036)):
* Water heaters using the [Home Comfort WiFi Module](https://www.amazon.com/Rheem-Comfort-Performance-Platinum-Heaters/dp/B00NOH3HK6)
* IKONIC SR-Series Condensing Tankless Water Heater

<br/>

Please [let me know on Discord](https://discord.gg/DmwrnkgvpC) if this feature works for your model so I can update this wiki.

<br/>

**Step-By-Step Instructions**

You will need to collect "Device Name" and "Active Key" by connecting directly to your device's WiFi. This unfortunately requires resetting your water heater's WiFi before reconnecting to your network.

1. Put your equipment in WiFi setup mode — for most controllers, press and hold the WiFi button
2. Connect to the WiFi network (e.g., *EcoNet-XXXX*)
3. Visit https://192.168.10.1/cred, and you should see something like the following:

```json
{
  "SYSTEM-KEY": "e2e699cb0bb0bbb88fc8858cb5a401",
  "SYSTEM-SECRET": "E2E699CB0BE6C6FADDB1B0BC9A20",
  "ACTIVE-KEY": "0123456789abcdef", <-- THIS IS YOUR ACTIVE KEY
  "DEVICE-NAME": "fedcba9876543210", <-- THIS IS YOUR DEVICE NAME
  "IDENTITY": "b4a8b572-3aee-4574-9e4c-ea6d989edc5a",
  "AUTH_URL": "rheem.clearblade.com",
  "CLOUDURL": "rheem.clearblade.com",
  "SAUTHPOR": 8906,
  "SCLODPOR": 1884
}
```

4. Copy the pieces you need and paste them into the config UI in the "Device Features" section
5. Reconnect your device to your WiFi network by opening the Rheem app and choosing "Add Product"

Once these have been added in the Homebridge Econet Rheem config UI, restart Homebridge and you should now start seeing more accurate real-time information in the Home app!