**[[TABLE OF CONTENTS|Guide:-Introduction]]**

# 5. Adding TouchDB To Your App

Assuming you're ready to start using TouchDB, here's how to get started.

## iOS or Mac OS

### Starting a new project? Just use Hello TouchDB!

If you're starting a new iOS project, **the fastest way to get going with TouchDB is to download [Hello TouchDB][HELLO]**, a complete Xcode project folder already configured with TouchDB and CouchCocoa and some stub app code that creates a database. All you'll need to do is unzip it, open the project, and start coding; you can skip everything else on this page.

If you want to add TouchDB to an existing project, though, read on ...

### Adding the frameworks

 1. Obtain the `TouchDB.framework`:
   1. Download the [latest release][RELEASES_IOS].
   2. Move the downloaded `TouchDB` folder wherever you'd like to keep it.
   3. Open the subfolder for your platform — iOS or Mac OS.
 2. Drag `TouchDB.framework` from that subfolder into the file list of your app's project window. (I recommend adding it to the "Frameworks" group, but it's not necessary.)
 3. In the window that appears, make sure the checkbox next to your app's target is checked.
 4. **Repeat the above steps with [`CouchCocoa.framework`][CC]** — this is the Objective-C API to TouchDB.
 5. For an **iOS** target:
   1. Go to the "Build Settings" tab of your app target's settings.
   2. Find the "Other Linker Flags" row in the "Linker" section, and add the flag `-ObjC`. (Note the capitalization.)
   3. Go to the "Build Phases" tab of the app target's settings.
   4. In the "Link Binary with Libraries" section, click the plus button and add `CFNetwork.framework`, `Security.framework`, `SystemConfiguration.framework`, `libsqlite3.dylib` and `libz.dylib`.
 6. Or for a **Mac OS** target, you'll need to make sure the framework is copied into your app's bundle:
  1. To to the "Build Settings" tab of your app target's settings.
  2. In the "Linker" section, edit "Runpath Search Paths" and add the path "`@loader_path/../Frameworks`".
  1. Now switch to to the "Build Phases" tab.
  2. Press the "Add Build Phase" button at the bottom of the window and create a new "Copy Files" phase.
  3. Set the phase's destination to "Frameworks".
  4. Press the "+" button below the phases' file list and select TouchDB.framework and CouchCocoa.framework to add them.
 7. Build your app to make sure there are no errors.

(For more details, and for a description of how to check out and build TouchDB from source, consult the [wiki page][BUILDING].)

### Initializing TouchDB in your app

Now you're ready to write code. The first step is to initialize TouchDB, probably in your application delegate's `applicationDidFinishLaunching` method. First add the necessary import directive:

    #import <CouchCocoa/CouchCocoa.h>

Then add the following to the `applicationDidFinishLaunching` method:

    CouchTouchDBServer* server = [CouchTouchDBServer sharedInstance];
    if (server.error) [self failed: server.error];
    self.database = [server databaseNamed: @"my-database"];  // db name must be lowercase!
    NSError* error;
    if (![self.database ensureCreated: &error]) [self failed: error];

* The call to `[self failed:]` is a placeholder for your actual error handling/reporting code -- if TouchDB is crucial to your app, you may have no option but to put up a fatal-error alert and then exit.
* This code creates a database named `my-database`. The name's not very important, but you'll probably want to personalize it anyway. Be aware that TouchDB does _not_ allow uppercase letters in database names: legal characters are lowercase letters, digits, and any of `_$()+-/`.
* The `CouchDatabase` object representing the database is stored into a `database` property of the app delegate. You'll need to declare and synthesize this property in the usual way.

## Android

(TBD)

**NEXT: [[Working With Documents In CouchCocoa|Guide:-Documents]]**



[TOUCHDB]: http://touchdb.org
[COUCHDB]: http://couchdb.apache.org
[SQLITE]: http://sqlite.org
[UUID]: http://en.wikipedia.org/wiki/Uuid
[CRUD]: http://en.wikipedia.org/wiki/Create,_read,_update_and_delete
[MVCC]: http://en.wikipedia.org/wiki/Multiversion_concurrency_control
[GUIDE]: http://guide.couchdb.org
[WEBDAV]: http://en.wikipedia.org/wiki/Webdav
[MAPREDUCE]: http://en.wikipedia.org/wiki/MapReduce
[RESTAPI]: http://wiki.apache.org/couchdb/Complete_HTTP_API_Reference
[RELEASES_IOS]: https://github.com/couchbaselabs/TouchDB-iOS/downloads
[CC]: https://github.com/couchbaselabs/CouchCocoa
[BUILDING]: https://github.com/couchbaselabs/TouchDB-iOS/wiki/Building-TouchDB
[COUCHCOCOA_API]: http://labs.couchbase.com/CouchCocoa/docs/
[COUCHDOCUMENT]: http://labs.couchbase.com/CouchCocoa/docs/interfaceCouchDocument.html
[RESTRESOURCE_API]: http://labs.couchbase.com/CouchCocoa/docs/interfaceRESTResource.html
[GETTINGSTARTED]: http://shop.oreilly.com/product/0636920020837.do
[HELLO]: https://github.com/downloads/couchbaselabs/TouchDB-iOS/HelloTouchDB_iOS.zip