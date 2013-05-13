
# SmartHome.Pi

## Requirements
   * Raspberry Pi
   * 1 GB SD card (2 GB Class 6 SD card or faster recommended)

### Optional
   * [busware.de ROT Extention](http://busware.de/tiki-index.php?page=ROT)
   * a good usb hub e.g. EXSYS

## Installation
   * Fetch the latest image zip file from https://sourceforge.net/projects/smarthome/files/
   * Unzip the image.
   * Write the image to your SD card
      * Linux/Mac OS dd bs=1M if=IMGFILE of=/dev/BLOCKDEVICESDCARD
      * Windows: <a href="http://sourceforge.net/projects/win32diskimager/">http://sourceforge.net/projects/win32diskimager/</a>
   * Optional: Increase the size of the root partitions.

## Visualisation
You could choose beetween two visualisations:
   * the default SmartHome.py visu: http://smarthome.local/
   * and the sophisticated smartVISU: http://smartvisu.local/

## Commandline
There are two usernames/passwords:
   * User: smarthome PW: asdf
   * User: root PW: asdf

At the first login you should change the password with `passwd`.

## SSH
You could use SSH to access your Pi. `ssh smarthome@smarthome.local` or `ssh root@smarthome.local`

## Installing Packages / Updating your system.
To update your system run `sudo apt-get update && apt-get dist-upgrade`.
And to install packages `sudo apt-get install PACKAGENAME`

## Updating smartVISU and SmartHome.py
We provide a simple script to update both projects: `smartupdate.sh`.

## Startup / Configuration

See the documentation of [SmartHome.py](http://mknx.github.com/smarthome/) and [smartVISU](http://code.google.com/p/smartvisu/) for a guide to configure your system.

There are init scripts for `eibd`, `owserver` and `smarthome.py`. They are started at boot time.
If you want to star/stop them: `/etc/init.d/SERVICE {start|stop|restart}`

### eibd
You could adapt the configuration in the `/etc/default/eibd` file.
By default the following values would be used:
<pre>
# /etc/default/eibd
EIB_ARGS="--daemon --Server --Tunnelling --Discovery --GroupCache --listen-tcp"
EIB_ADDR="0.0.1"
EIB_IF="tpuarts:/dev/ttyAMA0"
</pre>
If you want to KNX over a IP tunneling server:
<pre>
EIB_IF="ipt:<ROUTER-IP>"
</pre>
e.g. EIB_IF="ipt:23.23.23.23"

### owserver
The defaults for the owserver are:
<pre>
# /etc/default/owserver
OW_ARGS="--usb=ALL --i2c=ALL:ALL"
</pre>

