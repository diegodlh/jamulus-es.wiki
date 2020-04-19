[Home](Home) \> Running a Server

# Points to note before you start

**_Please make sure you read the overview on [Server Types](Choosing-a-Server-Type)_.** 

## Speed and latency - are you sure?

_The capability of the server itself (and the network it's on) is not the main determinant of the quality of a Jamulus session_

Much also depends on the clients' [hardware](https://github.com/corrados/jamulus/wiki/Hardware-Setup) and the networks that they are on. There is therefore no guarantee that you will achieve lower latency or better overall performance by having your own server. 

For most people, connecting to a public server showing a low ping time is enough.

**But of course, the more **public** servers we have around the world, the better!**


## Bandwidth - do you have enough?

You will need a minimum of 200Kbps multiplied by the number of people (who aren't on the server's own network) using your server. However, the actual usage will likely be more if people have set their clients to higher quality audio settings.

A typical jam might have 4 people, for which you would need 200Kbps * 4 = 800Kbs (0.8Mbps) up and down. So if you have a 10Mbits down and 1Mbps up broadband connection, **you may start running out of bandwidth if a fifth player joins**, particularly if other musicians choose settings that increase their usage. You may want to [check that you have enough speed](https://fast.com) for that. [Read more](Quality,-delay-and-network-bandwidth) about bandwidth use at different quality settings. 

## General

- The server should have at least 1.6GHz CPU frequency and 1GB RAM

- Running a server may require you to adjust any firewalls running on or outside of your machine. 

- Running a **private server** will require you to port forward on your router. 


# All OK? Get installing!

### [Windows](Server--Windows)
### [Macintosh](Server---Mac)
### [Linux](Server---Linux)
### [Raspberry Pi](Server---Raspberry-Pi)

# Having problems? Got issues?

See the [Server Troubleshooting FAQ](Server-Troubleshooting)


