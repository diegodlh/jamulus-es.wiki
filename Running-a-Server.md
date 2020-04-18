[Home](Home) \> Running a Server

## Before you start

**Please make sure you read the overview on [Server Types](Choosing-a-Server-Type).** 

The [F.A.Q](F.A.Q) page may also be helpful.

### Points to note

1. Running a server may require you to adjust any firewalls running on or outside of your machine. 

1. Some ISPs in Europe are using the [Address plus Port (A+P)](https://en.wikipedia.org/wiki/Address_plus_Port) technique to conserve address space. This will break Jamulus for those running servers at home. If you experience problems such as being unable to [connect to servers or an empty server list](https://sourceforge.net/p/llcon/discussion/533517/thread/b3eea395c4/), you may need to ask your ISP to give you a fixed address if possible.

1. If you do not want to register your server at the official central server (so that it does not show up in the server list of jamulus.dyndns.org), uncheck the "Register" check box. **However, you will need to configure your router to allow others to connect on UDP (not TCP) port 22124.** See [Running a Private Server](Running-a-Private-Server).

1. If you are running a client on same machine as the server, it's best to connect your client to `localhost` (or the IP address of the server's machine on your network if it's not the same). Do not connect via the sever's public (WAN) address.

1. Jamulus currently only supports the IPv4 protocol for server registration. If your internet router has a IPv6 address assigned to it, this may prevent your server being registered correctly.

1. While you can run both a server and a client on the same machine (although this might affect performance), you should not run more than one client on that machine.

1. The server should have at least 1.6GHz CPU frequency and 1GB RAM.


## Server installation guides

1. [Windows](Server--Windows)
1. [Macintosh](Server---Mac)
1. [Linux](Server---Linux)
1. [Raspberry Pi](Server---Raspberry-Pi)

## Running Servers

Refer to the [command line options](Command-Line-Options) for the runtime configuration of your server. 
