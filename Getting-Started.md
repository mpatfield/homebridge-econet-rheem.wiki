For the simplest setup, you only need your Rheem account email and password. For more options, see [Advanced Setup](https://github.com/mpatfield/homebridge-econet-rheem/wiki/Advanced-Setup)

⚠️ It is recommended to use a dedicated account for use with Homebridge.

Rheem allows only one device to subscribe to real-time updates per account, so if you open the Rheem app, the Homebridge plugin will stop receiving updates silently.

The plugin will eventually resubscribe after an extended period of inactivity, but you could miss updates in the meantime. Using a separate account will avoid this issue.

To get started, visit "Account Sharing" in the Rheem app menu.