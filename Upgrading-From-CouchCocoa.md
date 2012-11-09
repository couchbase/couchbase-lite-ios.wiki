The [public-api](https://github.com/couchbaselabs/TouchDB-iOS/commits/public-api) branch of TouchDB is a newer version that includes its own public API. In this version you no longer need the CouchCocoa framework. This has a number of benefits:

* Smaller code (this will probably shave about 300kbytes off your app!)
* Better performance (avoids lots of conversions to/from JSON and going through internal NSURLConnections)
* Simpler project setup

The downside is that the API isn't exactly the same as CouchCocoa, so you'll need to do some conversion on your code. This friendly wiki page is here to help.

You may also want to peruse the iOS demo app checked into `Demo-iOS/`, which has been converted to the new API.

## Setup

* Remove the TouchDB.framework and CouchCocoa.framework references from your project.
* Add the newer TouchDB.framework built from the `public-api` branch.

## Grunt-Work

The biggest changes are:

* You need to `#import <TouchDB/TouchDB.h>` instead of `<CouchCocoa/CouchCocoa.h>`.
* The new API uses the namespace prefix `TD` instead of `Couch`. So for example you need to rename all your uses of `CouchDocument` to `TDDocument`.

Fortunately I've written a little script that will make these changes for you; it's checked into the root directory of the project and called `CouchToTD.rb`. Just run it from the command-line and give it the names of all your source files (.h and .m) as parameters. It'll convert the files in place.

Your code isn't ready to compile yet, though! There are some changes you'll need to make by hand.

## Initializing TouchDB

The boilerplate code for initialization has changed. Instead of using `CouchTouchDBServer`, you use `TDDatabaseManager`, like so:

    // Open the database, creating it on the first run:
    NSError* error;
    TDDatabase* db = [[TDDatabaseManager sharedInstance] createDatabaseNamed: @"grocery-sync"
                                                                       error: &error];
    if (!db)
        [self showAlert: @"Couldn't open database" error: error fatal: YES];

(Change the database name to your own, of course!)

## Asynchronous To Synchronous

The new API is synchronous -- instead of using RESTOperation, it does everything right away and returns the result. This is easier to program for, and more consistent -- lots of CouchCocoa APIs ended up being synchronous anyway. So methods that used to return a `RESTOperation*` now return the result directly (which may just be a `BOOL`) and have an `error: (NSError**)error` parameter for returning an error in typical Cocoa style.

As an example, code that looked like this:

    // CouchCocoa:
    RESTOperation* op = [doc putProperties: props];
    [op onCompletion: ^{
        if (op.error)
            [self showErrorAlert: @"Couldn't save" error: op.error];
	}];
    [op start];

or like this: (using the `wait` method to make a call synchronous)

    // CouchCocoa:
    NSError* error;
    if (![[doc putProperties: props error: &error] wait: &error])
        [self showErrorAlert: @"Couldn't save" error: error];

would become:

    // New TouchDB API:
    NSError* error;
    if (![doc putProperties: props error: &error])
        [self showErrorAlert: @"Couldn't save" error: error];

## Views

There is no more design-document class. Instead you access views through `-[TDDatabase viewNamed:]`, which returns an instance of the new `TDView` class. View objects let you set their map/reduce functions, and vend `TDQuery` objects.

    TDView* view = [db viewNamed: @"byDate"];
    [view setMapBlock: MAPBLOCK({
        id date = [doc objectForKey: @"created_at"];
        if (date) emit(date, doc);
    }) reduceBlock: nil version: @"1.1"];
    TDQuery* query = [view query];

## Other Changes

* `CouchServer` becomes `TDDatabaseManager` (since there really isn't any server involved.)
* `CouchReplication` and `CouchPersistentReplication` are finally unified into a single `TDReplication` class. All replications are initially created as non-persistent; to make one persistent, set its `persistent` property.

## Anything Else?

If you get confused by anything else that still refuses to compile or run, please ask on the mobile-couchbase Google group. I'll update this document as needed if I forgot any important changes.