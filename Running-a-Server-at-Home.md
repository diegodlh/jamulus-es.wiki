[Home](Home) \> [Running a Server](Running-a-Server) \> Running at Home

**_Please ensure you have read the [server overview](Running-a-Server)_**

## Operating a central Jamulus server behind a NAT (network router)

\** **Do not do the following if you intend to run your server in [Public Mode](Choosing-a-Server-Type). In that case the NAT port is opened automatically.** \**

If a Jamulus central server is operated behind a NAT (network router), a port forwarding to the computer running the Jamulus server software has to be setup in the router. 

**The default port for the current version of the Jamulus software is UDP 22124.**

You have to open your firewall for the UDP (not TCP) protocol for the _destination port_ you run Jamulus server with.


E.g., for a Linksys router, this setting can be found in the following settings dialog:

![Linksys screenshot](http://llcon.sourceforge.net/images/Linksysportforwarding.jpg)

See also [portforward.com](https://portforward.com).

You do not need to open a port range as shown in the example above as long as you want to start only one instance of the Jamulus server on the same machine.

When using a different port than the default port of Jamulus server (22124) you have to enter the port number after the server name or ip address separated by a colon in the Jamulus client (e. g. jamulus.dyndns.org:22120).


***

Windows users: See also this excellent [guide to running a private server](https://www.facebook.com/notes/jamulus-online-musicianssingers-jamming/how-to-create-a-private-server-for-band-rehearsals/508642543044030/) by [Simon Tomlinson](https://www.facebook.com/simon.james.tomlinson?eid=ARBQoY3KcZAtS3pGdLJuqvQTeRSOo4gHdQZT7nNzOt1oPMGgZ4_3GERe-rOyH5PxsSHVYYXjWwcqd71a) on Facebook.  

