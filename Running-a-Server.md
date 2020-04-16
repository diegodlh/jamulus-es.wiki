[Home](Home) \> Running a Server

### Q: Will having my own server makes things better? 

_**The capability of the server itself (and the network it's on) is not the main determinant of the quality of a Jamulus session.**_

Much also depends on the clients' [hardware](https://github.com/corrados/jamulus/wiki/Hardware-Setup) and the networks that they are on. There is therefore no guarantee that you will achieve lower latency or better overall performance by having your own server. 

For most people, connecting to a public server showing a low ping time is enough.

**But of course, the more **public** servers we have around the world, the better!**

### Q: What about preventing random people joining our jams?

While having a [private server](Choosing-a-Server-Type) is ultimately the only way to ensure this, you can have multiple bands playing on the same server by selectively muting people you don't want to hear. 

Note also the "New Client Level" in your Jamulus settings, which means new connections to your server can have their volume set to 0%. 

### Q: I have created a server but it is joining the Central Server, hence I can't have my server for my band only

You probably run your server command line without removing the definition of the Central Server. Removing the following argument should prevent your server to join the public community

```
 --centralserver jamulus.fischvolk.de
```

### Q: If I don't register on the Server List, how can my bandmembers  connect?

Share them your public IP. Instead of selecting a server in the public list, they should copy paste this IP in the "Server Name/Address" field

<img src="https://github.com/corrados/jamulus/blob/master/src/res/homepage/connect.jpg"/>

### Q. What about bandwidth?

You will need a minimum of 600Kbps multiplied by the number of people (who aren't on the server's own network) using your server. However, the actual usage will likely be more if people have set their clients to higher quality audio settings.

A typical jam might have 4 people, for which you would need 600Kbps * 4 = 2,400Kbs (2.4Mbps) up and down. If you have a 10Mbits down and 1Mbps up broadband connection, you may start running out of bandwidth if a fifth player joins, or the other musicians choose settings that increase their usage. You may want to [check that you have enough speed](https://fast.com) for that. [Read more](Quality,-delay-and-network-bandwidth) about bandwidth use at different quality settings. 

## Before you start

Please make sure you read the overview on [Server Types](Choosing-a-Server-Type). 

### Points to note

1. Running a server may require you to adjust any firewalls running on or outside of your machine. 

1. Some ISPs in Europe are using the [Address plus Port (A+P)](https://en.wikipedia.org/wiki/Address_plus_Port) technique to conserve address space. This will break Jamulus for those running servers at home. If you experience problems such as being unable to [connect to servers or an empty server list](https://sourceforge.net/p/llcon/discussion/533517/thread/b3eea395c4/), you may need to ask your ISP to give you a fixed address if possible.

1. If you do not want to register your server at the official central server (so that it does not show up in the server list of jamulus.dyndns.org), uncheck the "Register" check box. **However, you will need to configure your router to allow others to connect on UDP (not TCP) port 22124.** See [Running a Private Server](Running-a-Private-Server).

1. If you are running a client on same machine as the server, it's best to connect your client to `localhost` (or the IP address of the server's machine on your network if it's not the same). Do not connect via the sever's public (WAN) address.

1. Jamulus currently only supports the IPv4 protocol for server registration. If your internet router has a IPv6 address assigned to it, this may prevent your server being registered correctly.

1. While you can run both a server and a client on the same machine (although this might affect performance), you should not run more than one client on that machine.

1. The server should have at least 1.6GHz CPU frequency and 1GB RAM.


## Server installation guides

### [Windows](Server--Windows)

### [Macintosh](Server---Mac)

### [Linux](Server---Linux)

### [Raspberry Pi](Server---Raspberry-Pi)