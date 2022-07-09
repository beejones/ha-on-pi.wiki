
# Wizard

After the booting of Raspbian you will see a basic wizard appearing.

It will ask for basic information such as:
* Locale and keyboard
* user 
* password
* Wifi
* Update to the latest software. This process might take a while.

After the update you will be prompted to restart the Pi.

After reboot the Pi will enter into the default raspbian screen.

# Remote Desktop

We want to access our Pi via a remote desktop session on the PC.
The first install we will do is to install xrdp.

To install any software we will need to open the terminal found in the upper task bar.sudo adduser

Now install the RDP software

```shell
sudo apt install xrdp -y
sudo adduser xrdp ssl-cert  
```
The only thing we need now is the ip address of our Pi and then we will be able to connect via our PC.
```shell
ifconfig
```



