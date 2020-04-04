[Home](Home) \> [Running a Server](Running-a-Server) \> Installing on Mac

**_Please ensure you have read the [server overview](Running-a-Server)_**

After installing Jamulus, you can run it in your chosen [server mode](Choosing-a-Server-Type) using the [Terminal program](https://www.macworld.co.uk/how-to/mac-software/how-use-terminal-on-mac-3608274/).

1. First, quit Jamulus if it is already running.

1. Start a Terminal session.

1. You will need to know the full path to the Jamulus application (example below) so that you can run the following command. It must be all on one line:

`/Applications/Jamulus.app/Contents/MacOS/Jamulus -s &`

Hit return to start the server. 

If you do not want to register your server at the official central server (so that it does not show up in the server list of jamulus.dyndns.org), uncheck the "Register" check box. **However, you will need to configure your router to allow others to connect.** See [Running a Server at Home](Running-a-Server-at-Home).

You can stop the server by quitting the server window, or by typing CTRL+C in the Terminal.


***

See also [Command Line Options](Command-Line-Options) for other parameters you can set.