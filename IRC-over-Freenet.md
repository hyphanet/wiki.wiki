It is possible to implement IRC (real time chat) over Freenet. It is likely to have lag in the region of 1 minute at the moment, (often around 30 seconds for FLIP) and 10 seconds if [this bug](https://bugs.freenetproject.org/view.php?id=3338) is implemented.

Efforts so far include:

###[FLIP](FLIP "wikilink") ([Freenet link](http://127.0.0.1:8888/USK@pGQPA-9PcFiE3A2tCuCjacK165UaX07AQYw98iDQrNA,8gwQ67ytBNR03hNj7JU~ceeew22HVq6G50dcEeMcgks,AQACAAE/flip/0/))

Written in C by SomeDude (author of [[FMS]]). 

It has no anti-spam features yet and is not connected to the [Web of Trust](Web-Of-Trust "wikilink"). It hammers the node constantly with requests. [ULPRs](Passive-Request "wikilink) should theoretically avoid the need for this, and automatically quench it. 

It appears to work, but does not have `/list` and is unmaintained.

###[RelayBot](https://github.com/Thynix/RelayBot)

An IRC bot which supports [FLIP](FLIP "wikilink") to connect regular IRC with IRC over Freenet.

Note that IRC and microblogging can be implemented in ways which are almost identical. See [Microblogging](Microblogging "wikilink").