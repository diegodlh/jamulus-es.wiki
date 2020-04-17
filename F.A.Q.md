[Home](Home) \> [Using Jamulus](Software-Manual) \> Frequently Asked Questions

# Running Jamulus as a client (playing with others)

### Q: How much bandwith and equipment do I need?

Please see the [overview page](Software-Manual)


# Servers - General

### Q: Will having my own server makes things better? 

_**The capability of the server itself (and the network it's on) is not the main determinant of the quality of a Jamulus session.**_

Much also depends on the clients' [hardware](https://github.com/corrados/jamulus/wiki/Hardware-Setup) and the networks that they are on. There is therefore no guarantee that you will achieve lower latency or better overall performance by having your own server. 

For most people, connecting to a public server showing a low ping time is enough.

**But of course, the more **public** servers we have around the world, the better!**

### Q: What about preventing random people joining our jams?

While having a [private server](Choosing-a-Server-Type) is ultimately the only way to ensure this, you can have multiple bands playing on the same server by selectively muting people you don't want to hear. 

Note also the "New Client Level" in your Jamulus settings, which means new connections to your server can have their volume set to 0%. 

### Q. What about bandwidth?

You will need a minimum of 200Kbps multiplied by the number of people (who aren't on the server's own network) using your server. However, the actual usage will likely be more if people have set their clients to higher quality audio settings.

A typical jam might have 4 people, for which you would need 200Kbps * 4 = 800Kbs (0.8Mbps) up and down. So if you have a 10Mbits down and 1Mbps up broadband connection, **you may start running out of bandwidth if a fifth player joins**, particularly if other musicians choose settings that increase their usage. You may want to [check that you have enough speed](https://fast.com) for that. [Read more](Quality,-delay-and-network-bandwidth) about bandwidth use at different quality settings. 

# Servers - Public

### Q. Why doesn't my server show up in the list?

As of April 2020, there are various reasons for this, but we are working to make it better. If you or your friends can't see your server, you may need to wait, or start your client with the `--showallservers` option and try connecting from there ([see this page](Command-Line-Options) on how to start your client with a config option).

# Servers - Private

### Q: **_Linux_**: I have created a server but it is joining the Central Server but I don't want it to.

To enable a private server, do not use the `--centralserver` (`-e`) option when starting your server command line.

### Q: If I don't register on the Server List, how can my band members  connect?

Given them your public IP (use [Google](https://www.google.com/search?q=whatsmyip)). Instead of selecting a server in the public list, they should put this address in the "Server Name/Address" field:

<img src="https://github.com/corrados/jamulus/blob/master/src/res/homepage/connect.jpg"/>


### Q: As IP for the server, do you use the official IP address or your local IP address ?

You should connect your own Jamulus client to the local IP address of the server since only you can see that. Everyone else needs your public address (see above question).

### Q: What port numbers can I use?

Keep the default UDP ports. The actual default port is documented by the [command line](https://github.com/corrados/jamulus/wiki/Command-Line-Options). At the time of writing this documentation, the port number is **22124**. 

### Q. Is a private server a direct server without contact to the Jamulus Central Server?

Yes. Please see [Server Types](Choosing-a-Server-Type)

### Q. Can I convert my private server to being a public one?

Yes. Simply check the "Make my Server Public" box in the server window and fill out the details. A public server will be immediately available on the public network, but it might take time to appear in the catalog. As of April 2020, one possible reason is that there are already too many public servers in the catalog and your server [should have to wait for more room](https://github.com/corrados/jamulus/issues/50).  



