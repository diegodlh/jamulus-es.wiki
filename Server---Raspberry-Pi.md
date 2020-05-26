[Home](Home) \> [Running a Server](Running-a-Server) \> Installing on Raspberry Pi

**_Please ensure you have read the [server overview](Running-a-Server)_**

_Jamulus has been tested on a Raspberry Pi 4 2Gb by Jamulus user [SIVA Frédéric](https://sourceforge.net/u/fredsiva/profile/)_

1. Install Raspbian Buster (allow [VNC](https://www.raspberrypi.org/documentation/remote-access/vnc/) and [SSH](https://www.raspberrypi.org/documentation/remote-access/ssh/README.md) for comfort, but will ultimately run without VNC for higher speed)
1. Edit [config.txt](https://www.raspberrypi.org/documentation/configuration/config-txt/) to enable boot without HDMI by adding `hdmi_force_hotplug=0`
1. Make sure you have the latest dependent packages, including Qt5:
`sudo apt-get install build-essential qtdeclarative5-dev qttools5-dev-tools libjack-jackd2-dev`
1. Find the latest official tagged release on this list: https://github.com/corrados/jamulus/releases
1. Use git to clone the source files to your system:
 
    `git clone https://github.com/corrados/jamulus.git`,
this will download the source to a local folder named jamulus
1. Checkout the latest release with the `git checkout <release_number>` command, where release_number is the latest tagged official release. Then compile the source code. **Note:** compiling with the `qmake "CONFIG+=nosound` option removes the ability to run Jamulus as a client with Jack audio, use this option if you are planning to only use your Raspberry Pi as a server:

    `cd jamulus`

    `git checkout r3_5_5`  _Replace r3_5_5 with the latest official release version_

    `qmake "CONFIG+=nosound" Jamulus.pro`

1. Run make and then install:
 
    `sudo make install`

    which will move the executable to /usr/local/bin/Jamulus

_For additional information, read the [install.md](https://github.com/corrados/jamulus/blob/master/INSTALL.md) instructions, and the [Linux headless server](https://github.com/corrados/jamulus/wiki/Server---Linux) instructions_

Connect Raspberry Pi with Ethernet cable to your router.

Test by starting as follows, and watch GUI on VNC (or HDMI)

`./Jamulus -s`

If all is well, run in your chosen server mode as follows (or use systemd unit script provided in the [Linux guide](Server---Linux)), for example:

`sudo chrt 99 ionice -c1 nice -n -20 ./Jamulus -s -n -e jamulus.fischvolk.de -o "yourServerName;yourCity;[country ID]"&`

**Please also see this [important note on Central Servers](Central-Servers).**

See also [Command Line Options](Command-Line-Options) for other parameters you can set.
***
# Upgrade Jamulus on Raspberry Pi

To upgrade Jamulus server, change the version in the `git checkout` command below to the latest [official tagged release](https://github.com/corrados/jamulus/releases).

If you are running Jamulus as a service, stop it
`sudo systemctl stop jamulus`

    `cd jamulus/`
    `git pull`
    `git checkout r3_5_4`
    `qmake "CONFIG+=nosound" Jamulus.pro`
    `make`
    `sudo cp Jamulus /usr/local/bin/Jamulus`

Optionally, instead of make and cp, you can run `sudo make install` which copies the file for you

If you run Jamulus as a service, restart it
`sudo systemctl start jamulus`

## If You Installed Jamulus Using the Old Wiki Instructions
If you installed Jamulus using the old Raspberry Pi Wiki Instructions, with the source files coming from SourceForge and going into a folder named "llcon-jamulus", (the command was `git clone https://git.code.sf.net/p/llcon/jamulus llcon-jamulus`) use these commands to upgrade.

If you are running Jamulus as a service, stop it
`sudo systemctl stop jamulus`

    `cd llcon-jamulus/`
    `git pull`
    `qmake "CONFIG+=nosound" Jamulus.pro`
    `make`
    `sudo cp Jamulus /usr/local/bin/Jamulus`

If you run Jamulus as a service, restart it
`sudo systemctl start jamulus`
