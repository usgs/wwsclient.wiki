# Helicorder Image

The Winston Client can display the values used to produce helicorder images. This included the 1-second wave extremes. This is most useful for plotting data over very long time spans.

```
$ java -jar wwsclient-1.3.1.jar --server=pubavo1.wr.usgs.gov --timeSpan=-1d --channel='ACH$BHZ$AV$--' --heli | head
dumping Heli data as text

2017-10-24 00:26:04.000,-799.0,-690.0
2017-10-24 00:26:05.000,-884.0,-690.0
2017-10-24 00:26:06.000,-918.0,-863.0
2017-10-24 00:26:07.000,-876.0,-842.0
2017-10-24 00:26:08.000,-920.0,-879.0
2017-10-24 00:26:09.000,-907.0,-877.0
2017-10-24 00:26:10.000,-897.0,-879.0
2017-10-24 00:26:11.000,-877.0,-810.0
$ 
```
