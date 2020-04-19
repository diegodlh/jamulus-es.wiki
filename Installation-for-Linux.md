[Home](Home) \> [Using Jamulus](Software-Manual) \> Linux installation

**Right now, we don't have any installation packages available, but compile the sources is quite easy.**

Required packages: 

- Build-Essential
- Qt4/Qt5 (devel packages, too!)
- Jack (devel packages, too!)
- [QjackCtl](https://qjackctl.sourceforge.io/) can be a good help configure jack

On the most common Linux distributions, the following command should prepare the system for compilation:

`sudo apt-get install build-essential libqt4-dev libjack-jackd2-dev`

On Fedora use:

`sudo dnf install jack-audio-connection-kit-dbus jack-audio-connection-kit-devel qt5-qtdeclarative-devel`

~~~
qmake Jamulus.pro
make clean
make
~~~

Run the application with `$ ./Jamulus`

Note that the "make clean" is essential to remove the automatically generated Qt files which are present in the .tar.gz file and may not match the Qt version you are using.

To use an external shared OPUS library instead of the built-in use qmake `"CONFIG+=opus_shared_lib" Jamulus.pro`.

To use this file configure the software with `qmake "CONFIG+=noupcasename" Jamulus.pro` to make sure the output target name of this software is jamulus instead of Jamulus.

Jamulus is also compatible with Qt5.



You will then need to set up your sound card with Jack (using for example the [QJackctl utility](https://qjackctl.sourceforge.io/) which you can install separately) so that Jamulus is using the correct inputs and outputs. 

## All installed?

Have a look at [Hardware Setup](Hardware-Setup)


