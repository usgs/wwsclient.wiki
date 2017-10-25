# RSAM

The Winston client can display RSAM values retrieved from Winston.

```
$ java -jar wwsclient-1.3.1.jar --server=pubavo1.wr.usgs.gov --timeSpan=-1d --channel='ACH$BHZ$AV$--' --rsam --rsamPeriod 600 | head
dumping RSAM as text

2017-10-24 00:23:04.000,153.829,
2017-10-24 00:23:05.000,50.130027,
2017-10-24 00:23:06.000,54.342,
2017-10-24 00:23:07.000,143.968333,
2017-10-24 00:23:08.000,128.280667,
2017-10-24 00:23:09.000,61.111333,
2017-10-24 00:23:10.000,97.106,
2017-10-24 00:23:11.000,69.619733,
$ ```