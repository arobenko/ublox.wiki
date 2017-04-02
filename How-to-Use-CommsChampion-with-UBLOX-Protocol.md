Please read the general instructions on [How to Use CommsChampion Tools](https://github.com/arobenko/comms_champion/wiki/How-to-Use-CommsChampion-Tools) first.

Click on <img src="https://github.com/arobenko/comms_champion/raw/master/comms_champion/app/cc_view/src/image/plugin_edit.png" width=20> to select and/or configure the plugins.

![select plugins](https://github.com/arobenko/archive/raw/master/ublox/wiki/plugins_select.png)

Chose "Serial Socket" as socket and "UBlox Protocol" as protocol plugins. While configuring the "Serial Socket" provide path to proper device file on Linux or COMx device on Windows.

Save your configuration as **default.cfg** file to force next start of the [CommsChampion Tools](https://github.com/arobenko/comms_champion#commschampion-tools) to use them right away without need to constantly reconfigure.

After applying the plugins, click on <img src="https://github.com/arobenko/comms_champion/raw/master/comms_champion/app/cc_view/src/image/connect.png" width=20> to connect to (open) the serial interface. If there is no error also click on <img src="https://github.com/arobenko/comms_champion/raw/master/comms_champion/app/cc_view/src/image/start.png" width=20> to allow reception of incoming messages.

When u-blox receiver is first powered up, it starts sending NMEA text messages out. If there is no error in connecting to the device, these messages will be shown as garbage data (because they don't have proper UBX protocol frame).

![ublox running](https://github.com/arobenko/archive/raw/master/ublox/wiki/ublox_running.png)

The u-blox receiver needs to be configured not to send the NMEA text messages out. For this purpose **CFG-PRT** message can be used. Click on <img src="https://github.com/arobenko/comms_champion/raw/master/comms_champion/app/cc_view/src/image/add.png" width=20> and find **CFG-PRT (USB)** message, then modify **inProtoMask** and **outProtoMask** fields.

![CFG-PRT configuration](https://github.com/arobenko/archive/raw/master/ublox/wiki/cfg_prt.png)

After clicking OK button, the message will appear in the bottom left "send" area. Click on its <img src="https://github.com/arobenko/comms_champion/raw/master/comms_champion/app/cc_view/src/image/start.png" width=20> button to send the prepared **CFG-PRT** message out.

![CFG-PRT sent](https://github.com/arobenko/archive/raw/master/ublox/wiki/cfg_prt_ack.png)

The **ACK-ACK** message should be received back and NMEA output stopped. Now, other configuration / polling messages can be created and sent to the device. The contents of response messages can be inspected by clicking on them.

![exchanging messages](https://github.com/arobenko/archive/raw/master/ublox/wiki/messages_exchange.png)



