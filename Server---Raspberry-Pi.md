[Home](Home) \> [Running a Server](Running-a-Server) \> Installing on Raspberry Pi

**_Please ensure you have read the [server overview](Running-a-Server)_**

_The following has been tested on a Raspberry Pi 4 2Gb by Jamulus user [SIVA Frédéric](https://sourceforge.net/u/fredsiva/profile/)_

1. Install Raspbian Buster (allow [VNC](https://www.raspberrypi.org/documentation/remote-access/vnc/) and [SSH](https://www.raspberrypi.org/documentation/remote-access/ssh/README.md) for comfort, but will ultimately run without VNC for higher speed)
1. Edit [config.txt](https://www.raspberrypi.org/documentation/configuration/config-txt/) to enable boot without HDMI by adding `hdmi_force_hotplug=0`
1. Make sure you have the latest dependant packages, including QT5
`sudo apt-get install build-essential qtdeclarative5-dev qttools5-dev-tools libjack-jackd2-dev`
1. Use the link to [Download Snapshot](https://sourceforge.net/p/llcon/jamulus/ci/master/tree/) to get the latest sources, or clone with git: `git clone https://git.code.sf.net/p/llcon/jamulus llcon-jamulus`
1. If necessary, unpack sources with `tar xvf Jam*.gz` 
1. Follow [install.md](https://github.com/corrados/jamulus/blob/master/INSTALL.md) instructions

Connect Raspberry Pi with Ethernet cable to your router.

Test by starting as follows, and watch GUI on VNC (or HDMI)

`./Jamulus -s`

If all is well, run in your chosen server mode as follows (or use systemd unit script provided in the [Linux guide](Server---Linux)), for example:

`sudo chrt 99 ionice -c1 nice -n -20 ./Jamulus -s -n -e jamulus.fischvolk.de -o "yourServerName;yourCity;[country ID]"&`

**Please also see this [important note on Central Servers](Central-Servers).**

***

See also [Command Line Options](Command-Line-Options) for other parameters you can set.