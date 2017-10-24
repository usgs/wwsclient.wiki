# SAC Output

Write data for the past 24 hours to a SAC file
```
$ java -jar wwsclient-1.3.1.jar --server=pubavo1.wr.usgs.gov --timeSpan=-1d --channel='ACH$BHZ$AV$--' --sac
Writing wave to SAC

Date: 2017-10-23 23:26:26
$ sac
 SEISMIC ANALYSIS CODE [11/11/2013 (Version 101.6a)]
 Copyright 1995 Regents of the University of California

SAC> r ACH_BHZ_AV_--_20171023152627-20171024152627.sac
SAC> lh
  
  
  FILE: ACH_BHZ_AV_--_20171023152627-20171024152627.sac - 1
 -----------------------------------------------------

       NPTS = 4319800
          E = 7.405098e+04
     IFTYPE = TIME SERIES FILE
      LEVEN = TRUE
      DELTA = 2.000000e-02
     DEPMIN = -2.147484e+09
     DEPMAX = 2.140000e+02
     DEPMEN = -3.233614e+05
     KZDATE = OCT 23 (296), 2017
     KZTIME = 23:26:26.480
      KSTNM = ACH
      KHOLE = --
     LOVROK = TRUE
      NVHDR = 6
     LPSPOL = TRUE
     LCALDA = TRUE
     KCMPNM = BHZ
     KNETWK = AV
SAC> q
$ 
```