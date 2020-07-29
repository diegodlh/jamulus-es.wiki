[Home](Home) \> [Using Jamulus](Getting-Started) \> Linux installation

**Right now, we don't have any official packages available for Jamulus, but compiling the sources is quite easy.**

## Get Jamulus

Open up a terminal window (command line - `CTRL+ALT+t` on Ubuntu and related distros), and get the sources for [latest release from here](https://github.com/corrados/jamulus/releases/latest) (or clone with git if you have git installed).

## Linux ISO Image for Jamulus 
Setting up Jack and Compilation of Sources is doable but you might want to consider the option of an bootable ISO image for Jamulus. 
Because the Linux Operating System is based on [Ubuntu Studio](https://ubuntustudio.org/), which is designed for Music Production, it might be an easier route to get Jamulus Service running on a Linux Operating System.

## Install the dependent packages

On **Ubuntu** (and [Ubuntu Studio](https://ubuntustudio.org/)) 18.04+, and on Debian 9 or 10, use this:

First, `sudo apt-get update` (or you may get "not found" messages)

`sudo apt-get install build-essential qt5-qmake qtdeclarative5-dev qt5-default qttools5-dev-tools libjack-jackd2-dev`

On **Debian** 11 (bullseye) or later, and Raspberry Pi Raspbian Buster release or later, use:

`sudo apt-get install build-essential qtdeclarative5-dev  qt5-default qttools5-dev-tools libjack-jackd2-dev` 

On **Fedora** use:

`sudo dnf install qt5-qtdeclarative-devel jack-audio-connection-kit-dbus jack-audio-connection-kit-devel`

You may also wish to consider using a [low-latency kernel]( https://help.ubuntu.com/community/UbuntuStudio/RealTimeKernel) (eg. for Ubuntu 18.04: `sudo apt-get install linux-lowlatency-hwe-18.04`) but it is not essential.

## Compile this bad boy
Install `git` on your Linux system if you haven't installed `git` already. Other skip `git` install:
```shell
sudo apt-get install git
```
First clone the repository
```shell
mkdir jam
cd jam
git clone https://github.com/corrados/jamulus.git
```

Now `cd` into the jamulus sources directory you downloaded:
```shell
cd jamulus
```
and compile the sources with the following commands (the last `make` may take several minutes to run):

~~~
qmake Jamulus.pro
make clean
make
sudo make install
~~~

**You will then need to set up your sound card with Jack** (using for example the [QJackctl utility](https://qjackctl.sourceforge.io/) which you can install separately from a package) so that Jamulus is using the correct inputs and outputs. Ensure the sound interface selected is the one you want, and that the sample rate is at 48000. Set the frames to 128 and periods at 2 at first, then experiment with lower or higher values from there.


**To run Jamulus, type `Jamulus`** (with a capital J) **on the command line** (you should see the Jamulus client window appear)

Jamulus puts itself into `/usr/local/bin`. You can now delete the sources directory. To upgrade Jamulus, download the new sources and repeat the above instructions.


## Notes for geeks

* The "make clean" is essential to remove the automatically generated Qt files which are present in the .tar.gz file and may not match the Qt version you are using.

* To use an external shared OPUS library instead of the built-in use qmake `"CONFIG+=opus_shared_lib" Jamulus.pro`.

* To use this file configure the software with `qmake "CONFIG+=noupcasename" Jamulus.pro` to make sure the output target name of this software is jamulus instead of Jamulus.

* As of version 3.5.3, Jamulus is no longer compatible with Qt4.

## All installed?

Have a look at [Hardware Setup](Hardware-Setup)


