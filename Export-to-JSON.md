When executing SLogVIZ with the ``-j``argument set to 1 or 2, all files given with the ``-f`` argument are parsed and saved as JSON files. SLogVIZ can then read in these JSON files much faster in the future. 

The different values of this argument specify, whether the whole data is saved or whether just the relevant data for SLogVIZ is saved.

Here is an example:

The plain syslog file:
~~~
Mar 23 22:17:40 hostA sourceA: event A
Mar 23 23:17:47 hostA sourceD: event C
~~~

The respective JSON file created with the argument `-j` set to 1:
~~~
{
    "logfile": {
        "name": "t.log",
        "lines": 2,
        "type": "syslog",
        "content": [
            {
                "logfile_entry": {
                    "id": 1,
                    "origin_name": "t.log",
                    "message": "event A",
                    "structured_data": "Mar 23 22:17:40 hostA sourceA: event A",
                    "timestamp": {
                        "datetime": "2017-03-23T22:17:40+00:00"
                    },
                    "hostname": "hostA",
                    "source": "sourceA"
                }
            },
            {
                "logfile_entry": {
                    "id": 2,
                    "origin_name": "t.log",
                    "message": "event A",
                    "structured_data": "Mar 23 23:17:47 hostA sourceD: event A",
                    "timestamp": {
                        "datetime": "2017-03-23T23:17:47+00:00"
                    },
                    "hostname": "hostA",
                    "source": "sourceD"
                }
            }
        ],
        "sources": [
            "sourceA",
            "sourceD"
        ]
    }
}
~~~


The respective JSON file created with the argument `-j` set to 2, here the `structured_data` is always empty:
~~~ 
{
    "logfile": {
        "name": "t.log",
        "lines": 2,
        "type": "syslog",
        "content": [
            {
                "logfile_entry": {
                    "id": 1,
                    "origin_name": "t.log",
                    "message": "event A",
                    "structured_data": "",
                    "timestamp": {
                        "datetime": "2017-03-23T22:17:40+00:00"
                    },
                    "hostname": "hostA",
                    "source": "sourceA"
                }
            },
            {
                "logfile_entry": {
                    "id": 2,
                    "origin_name": "t.log",
                    "message": "event A",
                    "structured_data": "",
                    "timestamp": {
                        "datetime": "2017-03-23T23:17:47+00:00"
                    },
                    "hostname": "hostA",
                    "source": "sourceD"
                }
            }
        ],
        "sources": [
            "sourceA",
            "sourceD"
        ],
        "structured_data": ""
    }
}
~~~