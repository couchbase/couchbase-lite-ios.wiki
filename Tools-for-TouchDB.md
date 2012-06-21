## NETWORK TRAFFIC ANALYSIS
* mitmproxy - "an SSL-capable man-in-the-middle proxy" 

> mitmproxy is a nifty command-line tool that lets you see (and/or intercept and modify) all the http traffic from your actual iOS device.

* [HTTPScoop](http://tuffcode.com/) — captures HTTP traffic to/from your Mac. Sort of like mitmproxy but requires less setup, although it won’t capture other devices, so it’s only useful when you’re running TouchDB on Mac OS.

## REMOTE DB VIEWING
[Graphical HTTP Client](http://www.uresk.net/httpclient/) — No-frills GUI for constructing HTTP requests and viewing the responses. Very useful for experimenting with the CouchDB REST API.

## LOCAL TOUCHDB VIEWING
* PhoneDisk + SQLite Manager - my personal (admittedly odd) local TouchDB-content-viewing setup

> I basically wanted to be able to see my iPhone's actual TouchDB contents while simultaneously running Xcode TouchDB logging + mitmproxy to log/visualize all relevant http network activity. PhoneDisk lets me mount my iPhone as a Finder-accessible drive, and then I can access any .touchdb files on it via SQLite Manager (which is a free Firefox add-on that seemed to have a better UX than the other half-a-dozen SQLite-viewing tools I tried), to check if filtered replication is working as I expect it to,.. etc.

## TESTING TOUCHDB
* TouchServ

> Mostly I’ve just been using it for testing TouchDB — I can start it up and then run the CouchDB unit tests against it. It’s also good for testing P2P TouchDB replication, since I need two copies of TouchDB running for that.