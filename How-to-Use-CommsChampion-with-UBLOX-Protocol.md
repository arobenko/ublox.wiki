Please read the general instructions on [How to Use CommsChampion Tools](https://github.com/arobenko/comms_champion/wiki/How-to-Use-CommsChampion-Tools) first.

Click on <img src="https://github.com/arobenko/comms_champion/raw/master/comms_champion/app/cc_view/src/image/plugin_edit.png" width=20> to select and/or configure the plugins.

![select plugins](https://github.com/arobenko/archive/raw/master/ublox/wiki/plugins_select.png)

Chose "Serial Socket" as socket and "UBlox Protocol" as protocol plugins. While configuring the "Serial Socket" provide path to proper device file on Linux or COMx device on Windows.

After applying the plugins, click on <img src="https://github.com/arobenko/comms_champion/raw/master/comms_champion/app/cc_view/src/image/connect.png" width=20> to connect to (open) the serial interface. If there is no error also click on <img src="https://github.com/arobenko/comms_champion/raw/master/comms_champion/app/cc_view/src/image/start.png" width=20> to allow reception of incoming messages.

When u-blox receiver is first powered up, it starts sending NMEA text messages out. If there is no error in connecting to the device, these messages will be shown as garbage data (because they don't have proper UBX protocol frame).

![ublox running](https://github.com/arobenko/archive/raw/master/ublox/wiki/ublox_running.png)


TODO


