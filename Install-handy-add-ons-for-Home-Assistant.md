# Terminal & SSH

We can connect to our Home Assistant container from the browser by installing Terminal & SSH.

Go to Settings/Add-on Store and find Terminal. Select the Official Add-on and press Install.

![Terminal](https://github.com/beejones/ha-on-pi/blob/main/img/ha-install-terminal.jpg)

# File editor

In the same way go to Settings/Add-on Store and find File editor. Press Install.

You will have an editor in the browser.

# Mosquitto broker MQTT

Our Home Assistant devices will be using the [MQTT protcol](https://mosquitto.org/). MQTT is an easy way to interact with your devices.

We will install the Mosquitto broker to handle the MQTT protocol.

Get over to Settings/Add-on store and search for Mosquitto to install.



# Zigbee2mqtt

When using zigbee devices this is a must have.
[Install zigbee2mqtt](https://github.com/zigbee2mqtt/hassio-zigbee2mqtt)

You will need to add one configuration to the add-on to tell the add-on which zigbee device you are using.
serial:
  port: /dev/ttyUSB0

