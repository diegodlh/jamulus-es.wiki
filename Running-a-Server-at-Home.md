[Home](Home) \> [Running a Server](Running-a-Server) \> Running at Home

**DO NOT DO THE FOLLOWING IF YOU ARE RUNNING YOUR SERVER IN [PUBLIC MODE](Choosing-a-Server-Type).**

In public mode, the NAT port is opened automatically.

***

**_Please ensure you have read the [server overview](Running-a-Server)_** It is also highly recommended to test your server in public mode **first ** so as to narrow down any subsequent problems in private mode.

## Operating a private server behind a home network router

### Port forwarding

Normally, people from outside your home network cannot see things inside it. So if you want to operate a Jamulus server at home, you need to open a hole in your router to let Jamulus clients connect to it. 

**The default port for the current version of the Jamulus software is UDP (not TCP) port 22124.**

Here's an example of the port forwarding settings in a Linksys router:

![Linksys screenshot](http://llcon.sourceforge.net/images/Linksysportforwarding.jpg)

See also [portforward.com](https://portforward.com).

You do not need to open a port range as shown in the example above as long as you want to start only one instance of the Jamulus server on the same machine.

Once you have your router set up, you can get your external IP address to give to your friends and they should be able to this to connect to your server [using Google](https://www.google.com/search?q=what+is+my+ip).

Note that if use a different port than the default port of Jamulus server (22124) you have to enter the port number after the server name or ip address separated by a colon in the Jamulus client (e. g. jamulus.dyndns.org:22120).

See also this excellent [guide to running a private server](https://www.facebook.com/notes/jamulus-online-musicianssingers-jamming/how-to-create-a-private-server-for-band-rehearsals/508642543044030/) by [Simon Tomlinson](https://www.facebook.com/simon.james.tomlinson?eid=ARBQoY3KcZAtS3pGdLJuqvQTeRSOo4gHdQZT7nNzOt1oPMGgZ4_3GERe-rOyH5PxsSHVYYXjWwcqd71a) on Facebook.  

## A note on dynamic DNS

Most domestic Internet connections will change their IP address after a period (days or weeks). To make it easier for people to connect to you, you may therefore also want set up a dynamic DNS address. You can do this on [the machine](https://www.online-tech-tips.com/computer-tips/ddns-dynamic-dns-service/) that you are running the Jamulus server on, or preferably your router [may support it](https://www.noip.com/support/knowledgebase/how-to-configure-ddns-in-router/).

Note also that your home router may also change the IP address of the machine that you are running your server on. In which case you may need either to give that machine a static IP, or simply port forward to all the addresses in your LAN. 







