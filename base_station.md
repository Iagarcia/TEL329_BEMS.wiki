# Base Station Documentation

The BS will comunicate the sensing region with MQTT protocol.

There are two objectives:
* Select Hardware and OS for MQTT's Broker Server.
* Implement MQTT Server

## Install Ubuntu Server on Raspberry Pi 3
Here is the [Oficial Documentation](https://ubuntu.com/download/raspberry-pi)

* 1. Download 
```
$ wget http://cdimage.ubuntu.com/releases/19.10.1/release/ubuntu-19.10.1-preinstalled-server-arm64+raspi3.img.xz?_ga=2.46361508.2043184029.1580670267-1861567525.1579569993
```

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

Default User: ubuntu

Default Password: ubuntu


* 6. Some utilities
Change keyboard layout
```
$ sudo dpkg-reconfigure keyboard-configuration
```
Reboot

Configure Wifi. First Look for Networks
```
$ 
```