# SmartHome.Pi 2.0

## Requirements
   * Basic Linux knowledge
      * Editor: vi, nano, ...
      * Process control: ps, kill, /etc/init.d
      * User access: ssh, passwd
      * and so forth
   * Raspberry Pi
   * 2 GB SD card - we recommend:
      * 20MB/s Class 10
      * SLC Flash
      * 4 or 8 GB

### Optional
   * For a KNX Connection a IP router (recommended) or [busware.de ROT Extention](http://busware.de/tiki-index.php?page=ROT)
   * a good usb hub e.g. EXSYS

## Installation and First Boot
   * Fetch the latest image zip file from https://sourceforge.net/projects/smarthome/files/
   * Unzip the image.
   * Write the image to your SD card
      * Linux/Mac OS dd bs=1M if=IMGFILE of=/dev/BLOCKDEVICESDCARD
      * Windows: <a href="http://sourceforge.net/projects/win32diskimager/">http://sourceforge.net/projects/win32diskimager/</a>
   * Boot the image: At the first time you start it will generate some keys and increase the root partition to use the whole SD card and reboots the system.

## Access

By default there is a `user: admin` with the `password: admin`.

### Web Interface

You could reach the smartVISU by browsing to [http://smartvisu.local/](http://smartvisu.local/).

At [https://smartcontrol.local/](https://smartcontrol.local/) you could find a password protected (admin:admin) interface to:
   * fetch system information like disk and memory usage
   * check services and restart them
   * update SmartHome.py and smartVISU
   * backup and restore your configuration settings
   * reboot your system
You could import the the [root ca cert](http://smartcontrol.local/certs/RootCA.crt) to trust the certificates used by the webserver.

If you cannot use the local addresses because you are using a vpn use the IP of your Pi:
   * http://IP/smartvisu/ instead of http://smartvisu.local/
   * https://IP:8080/ instead of https://smartcontrol.local/

### Windows Share
There are two shares provided by smarthome.local: SmartHome.py and smartVISU. Use the default user to log in.

### Commandline
If you have connected a monitor and keyboard you could log in using the default user. Or use use SSH to connect to the Pi `ssh admin@smarthome.local`.

As the first step you should do:
   * change your password: `passwd`

## Startup / Configuration

See the documentation of [SmartHome.py](http://mknx.github.com/smarthome/) and [smartVISU](http://code.google.com/p/smartvisu/) to adapt the configuration to your needs.

## Services
The image provides the following services:
   * eibd
   * owhttpd
   * owserver
   * smarthome.py

These are started at boot time. If you want to start/stop them: `/etc/init.d/SERVICE {start|stop|restart}`

If you want to change the startup settings of these services change the configuration files in the `/etc/default/` directory.

### eibd
<pre>
# /etc/default/eibd
#EIB_ARGS="--daemon --Server --Tunnelling --Discovery --GroupCache --listen-tcp"
#EIB_ADDR="0.0.1"
#EIB_IF="tpuarts:/dev/ttyAMA0"
</pre>
For example if you want to connect to KNX over a IP tunneling server:
<pre>
EIB_IF="ipt:&lt;ROUTER-IP&gt;"
</pre>
e.g. EIB_IF="ipt:23.23.23.23"


if you want to connect via ROT just remove the **#** in the default _etc/default/eibd_

### owhttpd
[http://smarthome.local:3001](http://smarthome.local:3001/)
<pre># /etc/default/owhttpd
#OW_ARGS="--server=127.0.0.1:4304 -p 3001 --readonly"
</pre>

### owserver
The defaults for the owserver are:
<pre>
# /etc/default/owserver
#OW_ARGS="--usb=ALL --i2c=ALL:ALL"
</pre>
