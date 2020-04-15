[Home](Home) \> [Using Jamulus](Software-Manual) \> Hardware

**For the Jamulus software to run stable it is recommended to use a PC with at least 1.5GHz CPU frequency.**

**Windows users**: Use a sound card with a native ASIO driver to ensure the lowest possible latencies. Or you can try using a [free ASIO driver](http://www.asio4all.org) instead.

## Compatible hardware

Success with Jamulus is partially dependent on the quality of your audio device / sound card. Some built-in sound cards will not have low enough latency, or good enough hardware, to work properly. Please see this list of [known good hardware](Sound-Devices).

## Points to note

* You must mute your direct signal and **only hear your instrument signal coming back from the server**. Otherwise you will not be in sync with the other musicians.

* When using a microphone while playing your other instrument, you can use a stereo audio input signal in your settings where one channel is connected to the instrument and the other channel is connected to a microphone signal. On the microphone channel an optional reverberation effect can be applied.

* See also [this forum discussion](https://sourceforge.net/p/llcon/discussion/533517/thread/d3dd58eedc/#b994) about using Garageband with Jamulus.


# Example Setups

## Simple audio interface connection

This is an example Windows client installation with audio device [Behringer U-CONTROL UCA202](https://www.amazon.com/Behringer-U-Phono-UFO202-Audiophile-Interface/dp/B002GHBYZ0).
The following instructions might be similar with other audio devices.

**The exact method of connecting your instrument will of course vary depending on your hardware.**

### 1. Plug the interface into a USB port on your computer 

In the future, always use the same USB port for the audio device. 

**Windows users**: Download and install the [free ASIO sound driver](http://www.asio4all.org). Some people have also reported success using [this ASIO native driver](http://www.behringerdownload.de/_software/BEHRINGER_2902_X64_2.8.40.zip), although it's not listed on Behringer's product pages as of April 2020.


### 2. Start Jamulus

Configure Jamulus to use the correct sound setup (see [this excellent guide](https://www.facebook.com/notes/jamulus-online-musicianssingers-jamming/idiots-guide-to-jamulus-app/510044532903831/) by [Simon Tomlinson](https://www.facebook.com/simon.james.tomlinson?eid=ARBQoY3KcZAtS3pGdLJuqvQTeRSOo4gHdQZT7nNzOt1oPMGgZ4_3GERe-rOyH5PxsSHVYYXjWwcqd71a) on Facebook). 

Make sure you have switched off the monitor button on your Behringer U-CONTROL UCA202 (otherwise you will hear both the original sound you are sending to the Jamulus server as well as the returning sound, and may get feedback).

### 3. Plug in your instrument and headphones 

Connect your instrument to the input plugs of the Behringer U-CONTROL UCA202. Plug in your headphones into the Behringer U-CONTROL UCA202.

### 4. Connect to a Jamulus server.

Have fun!

## Other examples

**This video documents a [live jam session](https://youtu.be/c8838jS2g3U).** I am using a Lexicon Omega USB audio card on a 2009 Mac Mini. My bandmates all use Windows 10 and have Behringer audio cards, e.g. the Behringer Xenyx 1204USB. My internet connection is 10 Mbps down / 1 Mbps upstream via DSL.

**Jamulus user [Andrew Evans](https://sourceforge.net/u/belvario/profile/)**: With bandmates all within one city (but spanning 2 ISPs) and achieving consistent 20ms ping time, running the server on a separate dedicated Windows machine and a client on a Macbook Pro. Remote players on Macbook Air. Everyone on wired Ethernet connections to their home router/gateways. We used WhatsApp video to see each other (with audio muted - it's funny to see how far behind the Whatsapp audio lags from Jamulus though!)

