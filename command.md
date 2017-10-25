# Arbitrary Winston Commands

Arbitrary commands can be sent to Winston with the result displayed to the terminal. This can be handy for advanced troubleshooting.

```
$ java -jar wwsclient-1.3.1.jar --server=pubavo1.wr.usgs.gov --command 'VERSION'
2017-10-24 04:27:36  INFO - Received 20 bytes.
PROTOCOL_VERSION: 3
^C$ 
```