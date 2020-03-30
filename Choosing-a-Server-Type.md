[Home](Home) \> [Running a Server](Running-a-Server) \> Server Types

**You can run your server in one of three "modes":**

### Private
You must give musicians the server address to connect their clients to. This is the default mode when starting the Jamulus server on Windows (see below for Linux and Mac configuration).

### Public
You list your server in the central server list that clients use by default. Musicians can then discover and connect to your server. On Windows, this mode is activated when checking the "Register my server..." checkbox (see below for Linux and Mac configuration).

### Central
Musicians must enter the address of your server in their Settings in their client’s "Central Server Address:" field. They will then see a Connection Setup list which is managed by your server. Other private servers can also register at your server so they can show up in that list. See configuration below for all platforms. _However, at the time of writing, there is no clear reason for running in this mode._

***

## Private mode
A typical minimal configuration for a private server might look like this:

`Jamulus -s -n`

`-s` Puts Jamulus into server mode

`-n` The server will run in daemon mode and no GUI is started

* If you are planning to run your server at home, please also [see this guide](Running-a-Server-at-Home).

* Windows users: See also this excellent [guide to running a private server](https://www.facebook.com/notes/jamulus-online-musicianssingers-jamming/how-to-create-a-private-server-for-band-rehearsals/508642543044030/) by [Simon Tomlinson](https://www.facebook.com/simon.james.tomlinson?eid=ARBQoY3KcZAtS3pGdLJuqvQTeRSOo4gHdQZT7nNzOt1oPMGgZ4_3GERe-rOyH5PxsSHVYYXjWwcqd71a) on Facebook.  


## Public mode
To run the server and have it listed in the default central server:

`Jamulus -s -n -e "jamulus.fischvolk.de" -o "yourServerName;Akhetaten;82" -w "Thanks for connecting!"`

`-e` The central server address

`-o` The set the name, city and country information, separated by semicolons

`-w` An optional welcome message which shows when first connecting to the server

The format for the `-o` option is: `[name];[city];[country as QLocale ID]`:

`[name]` is an arbitrary name (a string) - maximum 20 characters

`[city]` is the name of your city given as a string

`[country]` is an integer number as given in this list

## Central mode
As public mode, but with `-e localhost` and `-g` to send ping messages to the servers in the server list to keep NAT ports open. You then tell other server operators to configure their public mode servers with `-e yourserver.domain.com`


***

See also [Command Line Options](Command-Line-Options) for other parameters you can set.