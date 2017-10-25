# Text output

The Winston client can retrieve samples and display them as text. This is most useful for working with state of health channels.

```
$ java -jar wwsclient-1.3.1.jar --server=pubavo1.wr.usgs.gov --timeSpan=-1d --channel='ILW$VEP$AV$--' --txt | head
dumping samples as text

82
82
81
82
82
82
82
81
avo-130-118-183-190:target tparker$ 
```