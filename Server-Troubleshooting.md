[Home](Home) \> [Running a Server](Running-a-Server) \> Troubleshooting FAQ

# Servers - Public

### Q. Why doesn't my server show up in the list? Why isn't in registering?

As of April 2020, there are various reasons for this, but please see this important note on [Central Server limits](Central-Servers).

If you are registered OK and you or your friends can't see your server, you may need to wait, or start your client with the `--showallservers` option and try connecting from there ([see this page](Command-Line-Options) on how to start your client with a config option).

# Servers - Private

### Q: As IP for the server, do you use the official IP address or your local IP address ?

You should connect your own Jamulus client to the local IP address of the server since only you can see that. Everyone else needs your public address (see above question).

### Q: What port numbers can I use?

Keep the default UDP ports. The actual default port is documented by the [command line](https://github.com/corrados/jamulus/wiki/Command-Line-Options). At the time of writing this documentation, the port number is **22124**. 

### Q. Is a private server a direct server without contact to the Jamulus Central Server?

Yes. Please see [Server Types](Choosing-a-Server-Type)

### Q. Can I convert my private server to being a public one?

Yes. Simply check the "Make my Server Public" box in the server window and fill out the details. Remember that you also do not need to port forward if you have a public server.

### Q: **Headless Linux**: I have created a server but it is joining the Central Server but I don't want it to.

To enable a private server, do not use the `--centralserver` (`-e`) option when starting your server command line.

