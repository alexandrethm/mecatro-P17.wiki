# OS install and first SSH connection to the RPi (headless)
You'll need :
* Your computer
* A micro SD card, with an adapter to connect it to your computer
* A RPi
* An external wifi (such as your mobile phone, serving as a hotspot), to which your computer is connected

### Flash the OS on the micro SD card
At first we'll use Raspbian with a graphic interface (Raspbian Stretch with desktop), but in the long term we don't need the graphic interface (Raspbian Stretch Lite will be faster to load, and less bloated).
* Download the ISO [here](https://www.raspberrypi.org/downloads/raspbian/), or ask Alexandre for it.
* Unzip it
* Follow the procedure [here](https://www.raspberrypi.org/documentation/installation/installing-images/README.md), according to your OS (Windows, MacOS, Linux)

### Enable SSH connection
SSH connections are disabled by default on RPi. But there is a simple and fast solution to activate the SSH. You simply have to create an empty file named _ssh_ in the boot partition (without any extension).
For instance, on macOS : `touch /Volumes/boot/ssh`.

When the Pi is first started, it checks if the file exists and activates the SSH accordingly.

### Connect the Raspberry Pi to your Wi-Fi router
The SSH connection is now possible but there is still a step to make the Raspberry usable remotely, headless. Of course, I’m talking about making the connection to the router, which is paramount to using the Pi with SSH. It is also possible to connect to the RPi via Ethernet, but we won't do that here (wires will be annoying).

In order to configure the Wi-Fi connection when starting the Pi, we will create the wpa_supplicant.conf file in the boot partition.

The file must contains the following lines:
```
country=fr
update_config=1
ctrl_interface=/var/run/wpa_supplicant

network={
    ssid="HomeOneSSID"
    psk="passwordOne"
    priority=1
    id_str="homeOne"
}

network={
    ssid="HomeTwoSSID"
    psk="passwordTwo"
    priority=2
    id_str="homeTwo"
}
```
In the ssid line , you will replace RouterName with the name of your box, for example, Livebox-5678. For the psk field , this corresponds to the security code of your box, so replace Security by the key of your box. 

### Booting
The SD card is now ready to be inserted into the Raspberry Pi and to start it without a screen and without a keyboard . All you have to do is login SSH to finalize the configuration of the Raspberry Pi (change of passwords, extend the SD card, etc).

By default, the username is `pi` and the password is `raspberry`. As such, you can login to the RPi with
```
ssh pi@raspberrypi
```
and enter the default password (`raspberry`).

Next thing to do is change the password of `pi` user to `mecatro`
```
sudo passwd pi
``` 

Then, update all packages on the pi with
```
sudo apt-get update
sudo apt-get upgrade
```
This may take a while, and will eat quite a lot of data, so careful if it's your phone hotspot.

### Adding another wifi
You can change the RPi wifi config so that it connects to other networks, with the following command (via SSH)
```
sudo raspi-config
```

### Enabling serial connection
To use the serial port (TXD/RXD) on the RPi, you need to _enable_ it and  _disable the Serial Console_ in raspi-config first.
    - While connected through SSH to the RPi, run `sudo raspi-config`.
    - Then go to _5. Interfacing options_
    - Select _P6 Serial_
    - Say **No** to _Would you like a login shell to be accessible over serial?_
    - Say **Yes** to _Would you like the serial port hardware to be enabled?_
    - Then _Ok_ and _Finish_

### Shutting down
If you need to shut down the RPi, **don't unplug it directly**. Instead, run the following command (via SSH)
```
sudo shutdown now
```
The green led will blink for a few seconds, and **once it has stopped blinking** you can safely unplug it.