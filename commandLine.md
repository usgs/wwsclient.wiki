# Command Line Usage

The Winston client can be used at the command line to retrieve data and station information from a remote Winston. Features of the client include:
  * [[Retrieve samples and write to a SAC file|sac]]
  * [[Retrieve Samples and write to a text file|[txt]]
  * [[Retrieve RSAM values|rsam]]
  * [[Produce a helicorder image|heli]]
  * [[Send arbitary commands to Wisnton|command]]

```
$ java -jar wwsclient-1.3.1.jar --help

Usage:
  java -jar gov.usgs.volcanoes.winston.WWSClient [--help] (-s|--server) <server>
  [(-p|--port) <port>] [--command <command>] [--sac] [--txt] [--rsam]
  [--rsamPeriod <rsamPeriod>] [--heli] [--menu] [(-c|--channel) <channel>]
  [(-t|--timeSpan) <timeSpan>] [-v|--verbose]

I am the Winston Wave Server client.


  [--help]
        Prints this help message.

  (-s|--server) <server>
        Remote server.

  [(-p|--port) <port>]
        Remote port. (default: 16022)

  [--command <command>]
        Command string.

  [--sac]
        Write SAC output.

  [--txt]
        Write samples as text output.

  [--rsam]
        Write RSAM output.

  [--rsamPeriod <rsamPeriod>]
        RSAM period. (default: 300)

  [--heli]
        Write Helicorder output.

  [--menu]
        Retrieve server menu.

  [(-c|--channel) <channel>]
        Channel as 'S$C$N$L'

  [(-t|--timeSpan) <timeSpan>]
        Time span as yyyyMMddHHmm-yyyyMMddHHmm

  [-v|--verbose]
        Verbose logging.

$
```