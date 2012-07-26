Once you've [built TouchDB](Building-TouchDB) into your app, how do you, y'know, _use_ it?

## tl;dr: The Short Answer ##

1. Clone [CouchCocoa][CC] from GitHub. This implements a high-level Objective-C API for TouchDB (or CouchDB).
2. [Follow the instructions][CCREADME] to build it and link it into your app.
3.  At launch time instantiate a [CouchTouchDBServer][TDBSERVER] object, then use it to create databases and documents. (The iOS and Mac demo apps in the TouchDB project show how to do this.)

Here's an example of what you'd put in your `applicationDidFinishLaunching` method:

    CouchTouchDBServer* server = [CouchTouchDBServer sharedInstance];
    if (server.error) [self failed: server.error];
    self.database = [server databaseNamed: @"grocery-sync"];
    NSError* error;
    if (![self.database ensureCreated: &error]) {
        [self failed: error];

From here on you can ignore TouchDB itself and use CouchCocoa as though you were talking to a CouchDB server.

## If You Don't Use CouchCocoa ##

If you don't want to use CouchCocoa, you can access the CouchDB-compatible REST API pretty easily. You'll just need a bit of code at launch time to initialize TouchDB:

    #import <TouchDB/TDServer.h>
    
    NSError* error;
    NSURL* rootURL = TDStartServer(@"/path/to/data/dir", &error);
    if (!rootURL) [self failed: error];

If your copy of TouchDB does not have the `TDStartServer` function (it was added just after version 0.92), you can use the longer equivalent:

    #import <TouchDB/TouchDB.h>
    
    NSError* error;
    TDServer* tdServer = [[[TDServer alloc] initWithDirectory: @"/path/to/data/dir"
                                                        error: &error] autorelease];
    if (!tdServer) [self failed: error];
    [TDURLProtocol setServer: tdServer];
    NSURL *rootURL = [TDURLProtocol rootURL];

_NOTE: Do not make other calls to "`TD*`" classes exported by TouchDB. These classes are internal API; they're poorly documented and subject to change._

You'll need to pass in a real directory instead of `/path/to/data/dir`, of course. This is where TouchDB will store database and attachment files. We suggest using a subdirectory of your app's Application Support directory. (`TouchServ.m` in the TouchDB sources includes a `GetServerPath()` function that you might want to copy & paste.)

Once this has run, `rootURL` is now the root URL of the server. Create your own URLs relative to it and put them in NSURLRequests, as though you were talking to a CouchDB (or Couchbase Mobile 2) server.

## The Full Answer ##

TouchDB is a bit unusual for a library in that it's [currently] primarily called not through its own API, but through HTTP. Except it's not really HTTP; you use NSURLConnection and it looks like you're talking to a web server, but you're not.

Let me explain. TouchDB is modeled after [CouchDB][COUCHDB], which is a database server that's accessed via a [REST][REST] API over HTTP. To make it easy to adapt CouchDB client apps, TouchDB implements a mostly-compatible API. Only since TouchDB lives in the same process as your app, there's no need for actual TCP connections.

Instead, TouchDB implements an [NSURLProtocol][NSURLP], which lets it register a URL scheme. Any NSURLRequest with the scheme "touchdb:" gets handed off to TouchDB to process, intead of to the regular HTTP handler. TouchDB then interprets the request and creates a response that gets returned to the NSURLConnection delegate.

This is nice because

* Cocoa code that talks to CouchDB (like CouchCocoa) can work with TouchDB with little or no modification other than changing the server URL.
* There's no need to open any TCP socket, even over the loopback interface (as [Couchbase Mobile 2][CBMI] does). This gets rid of a whole lot of complications, especially on iOS, and eliminates the worry of other apps on the device snooping into the database.
* It runs the database requests on a background thread (managed by NSURLConnection) so they don't block the UI.
* It allows for the future possibility of implementing [CouchApps][COUCHAPP] that could run in a UIWebView.

The drawback is that it's a bit awkward to fire up an NSURLConnection every time you want to call the database. Which is why CouchCocoa exists, to wrap that in idiomatic Objective-C.

This may seem a little bit convoluted — calling a native API that makes an HTTP request that isn't really sent over the network but decoded and interpreted by a local library that sends back an HTTP response that's decoded into a callback to your native code — and it is, but it was easy to implement and it works. At some point in the future we may just cut out the middleman by re-implementing CouchCocoa to talk to TouchDB directly. The good news is that doing this will be transparent to existing apps; they'll just get a bit smaller and faster. 

The moral is: don't worry about what's going on under the hood. It seems to work well for now; and if we need to speed it up later, we know how, and we can do it without breaking your app.

[CC]: https://github.com/couchbaselabs/CouchCocoa
[CCREADME]: https://github.com/couchbaselabs/CouchCocoa/blob/master/README.md
[TDBSERVER]: https://github.com/couchbaselabs/CouchCocoa/blob/touchdb/Couch/CouchTouchDBServer.h
[COUCHDB]: http://couchdb.apache.org
[REST]: http://en.wikipedia.org/wiki/Representational_state_transfer
[NSURLP]: http://developer.apple.com/library/mac/#documentation/Cocoa/Reference/Foundation/Classes/NSURLProtocol_Class/Reference/Reference.html
[CBMI]: http://www.couchbase.org/get/couchbase-mobile-for-ios/current
[COUCHAPP]: http://couchapp.org/page/index