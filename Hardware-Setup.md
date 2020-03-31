[Home](Home) \> [Using Jamulus](Software-Manual) \> Hardware

**For the Jamulus software to run stable it is recommended to use a PC with at least 1.5GHz CPU frequency.**

**Windows users**: It is recommended to use a sound card with a native ASIO driver. This ensures the lowest possible latencies (or you can try using a [free ASIO driver](http://www.asio4all.org) instead)

## Points to note

* You must mute your direct signal and **only hear your instrument signal coming back from the server**. Otherwise you will not be in sync with the other musicians.

* When using a microphone while playing your other instrument, you can use a stereo audio input signal in your settings where one channel is connected to the instrument and the other channel is connected to a microphone signal. On the microphone channel an optional reverberation effect can be applied.


***


**Sound cards which tested and verified to work well with Jamulus:**

* Soundblaster live with kX ASIO driver

* Soundblaster Audigy 4

* Behringer UCA202 (USB audio)

* Behringer XENYX 502 (USB audio)

## Example Setup

This is an example Windows client installation with audio device [Behringer U-CONTROL UCA202](https://www.amazon.com/Behringer-U-Phono-UFO202-Audiophile-Interface/dp/B002GHBYZ0).
The following instructions might be similar with other audio devices.

**The exact method of connecting your instrument will of course vary depending on your hardware.**

### 1. Plug in your Behringer U-CONTROL UCA202 into an USB port. 

In the future, always use the same USB port for the audio device. 

Download and install the [Behringer U-CONTROL UCA202 device driver](https://www.behringer.com/Categories/Behringer/Computer-Audio/Interfaces/UCA202/p/P0484/Downloads). Follow the installation instructions in the README file and the installer software.

### 2. Start Jamulus.

Open the general settings page and make sure you are using the Behringer audio device driver. You can push the ASIO setup button to see the Behringer device control panel - the standard settings work fine.

Make sure you have switched off the monitor button on your Behringer U-CONTROL UCA202 (otherwise you will hear both the original sound you are sending to the Jamulus server as well as the returning sound, and may get feedback).

### 3. Plug in your instrument and headphones 

Connect your instrument to the input plugs of the Behringer U-CONTROL UCA202. Plug in your headphones into the Behringer U-CONTROL UCA202.

### 4. Connect to a Jamulus server.

Have fun!