# Install

## Remark
During the process, your ip might changes because of changes to the network stack. Please reconnect ssh when this happens.


See [Home Assistant](https://github.com/home-assistant/supervised-installer)

When installing the Agent for Home Assistant OS, you need to head to this [releases](https://github.com/home-assistant/os-agent/releases/latest) page.

Run (update to the latest version):
```shell
wget https://github.com/home-assistant/os-agent/releases/download/1.2.2/os-agent_1.2.2_linux_armv7.deb
sudo dpkg -i ./os-agent_1.2.2_linux_armv7.deb
```
This command cannot run in ssh and needs to be done directly on Pi.
```shell
sudo apt install apparmor -y
```

## Open Home Assistant

Open a browser and head over to the local page: http://<your ip>:8123/