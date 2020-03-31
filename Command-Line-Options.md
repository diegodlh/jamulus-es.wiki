[Home](Home) \> Configuring Jamulus

While the most common functions in Jamulus can be set using the GUI, Jamulus can also be controlled using these options on the command line. Exactly how you do this will depend on your operating system. 

For example on Windows to enable logging: right-click on the Jamulus shortcut and choosing "Properties" > Target. Add the necessary option(s):

`"C:\Program Files (x86)\Jamulus\Jamulus.exe -l 'C:\Users\Kate\Documents\jamulus.log'"`




|  |              |                                                                             |
|-----------|------------------|-----------------------------------------------------------------------------|
| -a        | --servername     | server name, required for HTML status (server only)                         |
| -c        | --connect        | connect to given server address on startup (client only)                    |
| -e        | --centralserver  | address of the central server (if not jamulus.fischvolk.de) (server only)                                 |
| -g        | --pingservers    | ping servers in list to keep NAT port open (central server only)            |
| -h, -?    | --help           | this help text                                                              |
| -i        | --inifile        | initialization file name (client only)                                      |
| -j        | --nojackconnect  | disable auto Jack connections (client only)                                 |
| -l        | --log            | enable logging, set file name                                               |
| -L        | --licence        | a licence must be accepted on a new connection (server only)                |
| -m        | --htmlstatus     | enable HTML status file, set file name (server only)                        |
| -n        | --nogui          | disable GUI                                                                 |
| -o        | --serverinfo     | server location details in the format:                                      |
|           |                  | [name];[city];[country as QLocale ID]; ...                                  |
|           |                  | [server1 address];[server1 name]; ...                                       |
|           |                  | [server1 city]; ...                                                         |
|           |                  | [server1 country as QLocale ID]; ...                                        |
|           |                  | [server2 address]; ... (server only)                                        |
| -p        | --port           | local udp port number. default is 22124 (server only)                                             |
| -R        | --recording      | enables recording and sets directory to contain recorded jams (server only) |
| -s        | --server         | start server                                                                |
| -u        | --numchannels    | maximum number of channels. default 10, max 50 (server only)                                    |
| -w        | --welcomemessage | welcome message on connect (server only)                                    |
| -y        | --history        | enable connection history and set file name (server only)                   |
| -D        | --histdays       | number of days of history to display (server only)                          |
| -z        | --startminimized | start minimizied (server only)                                              |
|           | --ctrlmidich     | MIDI controller channel to listen (client only)                             |