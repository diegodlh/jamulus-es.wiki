[Home](Home) \> Configuring Jamulus

While the most common functions in Jamulus can be set using the GUI, Jamulus can also be controlled using these options on the command line. Exactly how you do this will depend on your operating system. 

For example, on Windows to enable recording with the `-R` option: right-click on the Jamulus shortcut and choose "Properties" > Target. Add the necessary arguments to Jamulus.exe:

`"C:\Program Files (x86)\Jamulus\Jamulus.exe" -s -R "C:\path\to\your\Jam Recordings"`

For Macintosh, start a Terminal window and run Jamulus with the desired options like this:

`/Applications/Jamulus.app/Contents/MacOS/Jamulus -s -R "/path/to/your/jam recordings"`




| Short |    Long name         |                                                                             |
|-----------|------------------|-----------------------------------------------------------------------------|
|-a |--servername     | Server name, required for HTML status (server only)                         |
|-c |--connect        | Connect to given server address on startup (client only)                    |
|-e |--centralserver  | Makes the server public. [See note below](https://github.com/corrados/jamulus/wiki/Command-Line-Options#notes). (server only)                                 |
|-F |--fastupdate    | Use 64 samples frame size mode (server only)            |
|-g |--pingservers    | Ping servers in list to keep NAT port open (central server only)            |
|-h,-?|--help           | This help text                                                              |
|-i |--inifile        | Initialization file name                                      |
|-j |--nojackconnect  | Disable auto Jack connections (client only)                                 |
|-l |--log            | Enable logging, set file name                                               |
|-L |--licence        | A licence must be accepted on a new connection (server only)                |
|-m |--htmlstatus     | Enable HTML status file, set file name (server only)                        |
|-n |--nogui          | Disable GUI                                                                 |
|-o |--serverinfo     | Server location details in the format (see also [QLocale](https://doc.qt.io/qt-5/qlocale.html#Country-enum)): (server only)                                      |
|    |                  | `[name];[city];[[country as QLocale ID]];` ...                                  |
|     |                  | `[server1 address];[server1 name]; ... `                                      |
|     |                  | `[server1 city]; ...`                                                         |
|    |                  | `[server1 country as QLocale ID]; ... `                                       |
|    |                  | `[server2 address]; ...`                                         |
|-p |--port           | Local udp port number. default is 22124 (server only)                                             |
|-R  |--recording      | Enables recording and sets directory to contain a recording in [REAPER](https://en.wikipedia.org/wiki/REAPER) format. Recording stops when server stops (last person leaves) (server only) 
|-s |--server         | Start in server mode                                                               |
|-u |--numchannels    | Maximum number of channels. Default is 10, max 50 (server only)                                    |
|-w |--welcomemessage | Welcome message on connect (server only)                                    |
|-y  |--history        | Enable connection history and set file name as `.svg` format (server only)                   |
|-D |--histdays       | Number of days of history to display (server only)                          |
|-z |--startminimized | Start minimizied (server only)                                              |
|  |--ctrlmidich     | MIDI controller channel to listen on (client only, see [Tips & Tricks](Tips,-Tricks-&-More))                             |
|  |--clientname     | client name (window title and jack client name) (client only)                             |

### NOTES

As of Jamulus v3.5.4, you can set a musical genre using `--centralserver` as follows. This will put the server in the relevant list when viewed by the client.

| Genre |   Server address           |
|-----------|------------------|
|**All/Any** |`jamulusallgenres.fischvolk.de:22224`    |
|**Rock**|`jamulusrock.fischvolk.de:22424`|
|**Jazz**|`jamulusjazz.fischvolk.de:22324`|
|**Classical/Folk/Choir**|`jamulusclassical.fischvolk.de:22524`|
|Default _(deprecated as of Jamulus v3.5.4)_|`jamulus.fischvolk.de:22124`|

