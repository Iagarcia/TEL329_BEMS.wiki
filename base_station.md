# Base Station Documentation

The BS will comunicate the sensing region with MQTT protocol.

There are two objectives:
* Select Hardware and OS for MQTT's Broker Server.
* Implement MQTT Server

## Install OS on Raspberry Pi 3

* 1. Download

Here is the [Oficial Ubuntu Server Download](https://ubuntu.com/download/raspberry-pi)

Here is the [Oficial Raspbian Download](https://www.raspberrypi.org/downloads/raspbian/)

* 2. Check SD Card
```
$ lsblk -p
```

Look for SD card, for example **/dev/mmcblk1**

* 3. Unmount Disc
```
$ umount <path drive address>
```

* 4. Flash SD Card (If file in .xz)
```
$ xzcat ~/Downloads/<image-file.xz> | sudo dd of=<path drive address> bs=32M status=progress
```
(Else)
```
$ sudo dd if=~/Downloads/<image-file> of=<drive address> bs=32M status=progress

```

* 5. Finalize process
```
$ sync
```

Now the SD Card is ready to be inserted on Raspi3

* 6. Some Raspbian utilities

[Manage Users](https://www.raspberrypi.org/documentation/linux/usage/users.md)

[Configure SO (Keyboard, Network, etc)](https://www.raspberrypi.org/documentation/configuration/raspi-config.md)

## Implement MQTT Server
It will be used [Mosquito Oracle for Raspbian](https://mosquitto.org/blog/2013/01/mosquitto-debian-repository/)