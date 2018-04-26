When executing SLogVIZ with the ``-j``argument set to 1 or 2, all files given with the ``-f`` argument are parsed and saved as JSON files. SLogVIZ can then read in thes JSON files much faster in the future. 

The different values of this argument specify, whether the whole data is saved or whether just the relevant data for SLogVIZ is saved.

Here is an example:

The plain syslog file:
~~~
Mar 23 22:17:40 hostA sourceA: event A
Mar 23 22:17:41 hostA sourceC: event C
Mar 23 22:17:42 hostA sourceB: event C
Mar 23 22:17:42 hostA sourceB: event C
Mar 23 22:17:53 hostA sourceB: event C
Mar 23 23:17:47 hostA sourceD: event A
~~~