[Home](Home) \> [Running a Server](Running-a-Server) \> Installing on Mac

**_Please ensure you have read the [server overview](Running-a-Server)_**

After installing Jamulus, you can run it in your chosen [server mode](Choosing-a-Server-Type) using the [Terminal program](https://www.macworld.co.uk/how-to/mac-software/how-use-terminal-on-mac-3608274/).

1. First, quit Jamulus if it is already running.

1. Start a Terminal session.

1. You will need to know the full path to the Jamulus application (example below) so that you can run the following command. It must be all on one line:

`/Applications/Jamulus.app/Contents/MacOS/Jamulus -s -n -e "jamulus.fischvolk.de" -o "yourServerName;Akhetaten;82" -w "Thanks for connecting" &`

**Note**: _Some characters in the `-w` text may cause problems (eg exclamation points or question marks). It's best to avoid these._

Hit return to start the server. 

If using the `-n` option, the process will run in the background (as a daemon). You will need to stop/restart it using the [method of your choice](https://setapp.com/how-to/how-to-view-and-kill-processes-on-mac).

Note that it is possible, but not recommended for performance reasons, to run both a server and a client on the same machine.