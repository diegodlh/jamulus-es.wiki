[Home](Home) \> [Running a Server](Running-a-Server) \> Server Types

**You can run your server in one of three "modes":**

### Public
This is the default. Your server will be listed in the central server list that clients use by default. Musicians can then discover and connect to your server. This mode is activated by the "Register my server..." checkbox (or the `-o "yourServerName;yourCity;[country ID]"` option on the [command line](Command-Line-Options))

### Private
You must give musicians your server address to connect their clients to. See also [Running a Server at Home](Running-a-Server-at-Home). This mode is activated by un-checking "Register my server..." ((or using the `-e localhost` option on the [command line](Command-Line-Options))

### Central
Musicians must enter the address of your server in their Settings in their client’s "Central Server Address:" field. They will then see a Connection Setup list which is managed by your server. Other private servers can also register at your server so they can show up in that list. See configuration below for all platforms. This mode is activated by over-riding the "Central Server Address" field ((or using the `-e localhost` option on the [command line](Command-Line-Options) without `-o`) _However, at the time of writing, there is no clear reason for running in this mode._


***

See also [Command Line Options](Command-Line-Options) for other parameters you can set.