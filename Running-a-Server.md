[Home](Home) \> Running a Server

### Q: Will having my own server makes things better? 

_**The capability of the server itself (and the network it's on) is not the main determinant of the quality of a Jamulus session.**_

Much also depends on the clients' [hardware](https://github.com/corrados/jamulus/wiki/Hardware-Setup) and the networks that they are on. There is therefore no guarantee that you will achieve lower latency or better overall performance by having your own server. 

For most people, connecting to somebody else's server showing a low ping time is enough.

**But of course, the more **public** servers we have around the world, the better!**

### Q: What about preventing random people joining our jams?

While having a [private server](Choosing-a-Server-Type) is ultimately the only way to ensure this, you can have multiple bands playing on the same server by selectively muting people you don't want to hear. 

Note also the "New Client Level" in your Jamulus settings, which means new connections to your server can have their volume set to 0%. 

## Before you start

Please read the overview on [Server Types](Choosing-a-Server-Type). And if you are planning on running your server at home as opposed to a 3rd party host, be sure to read [Running a Server at Home](Running-a-Server-at-Home).

### Points to note

* Minimum Internet connection speed for the server is 200kByte/s up and downstream, but at least 1Mbps is recommended if you are running a server at home (typical bandwidth in/out is about 150-250kByte/s with 3-5 people), and ping times not exceed 40ms average.

* The server should have at least 1.6GHz CPU frequency and 1GB RAM.

* If you do not want to register your server at the official central server (so that it does not show up in the server list of jamulus.dyndns.org), uncheck the "Register" check box. **However, you will need to configure your router to allow others to connect.** See [Running a Server at Home](Running-a-Server-at-Home).

* When testing a public server, there is a common network routing issue which means you will likely NOT see your server in your client's server list. However, those outside your local network should be able to see it. When your server is visible to clients, you should see entries in your logs.

* Jamulus currently only supports the IPv4 protocol for server registration. If your internet router has a IPv6 address assigned to it, this may prevent your server being registered correctly.

* While you can run both a server and a client on the same machine (although this might affect performance), you should not run more than one client on that machine.


## Server installation guides

### [Windows](https://github.com/corrados/jamulus/wiki/Server--Windows)

### [Macintosh](https://github.com/corrados/jamulus/wiki/Server---Mac)

### [Linux](https://github.com/corrados/jamulus/wiki/Server---Linux)

### [Raspberry Pi](https://github.com/corrados/jamulus/wiki/Server---Raspberry-Pi) (coming soon)