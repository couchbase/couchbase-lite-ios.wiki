The [public-api](https://github.com/couchbaselabs/couchbase-lite-ios/commits/public-api) branch of Couchbase Lite is a newer version that includes its own public API. In this version you no longer need the CouchCocoa framework. This has a number of benefits:

* Smaller code (this will probably shave about 300kbytes off your app!)
* Better performance (avoids lots of conversions to/from JSON and going through internal NSURLConnections)
* Simpler project setup

The downside is that the API isn't exactly the same as CouchCocoa, so you'll need to do some conversion on your code. This friendly wiki page is here to help.

You may also want to peruse the iOS demo app checked into `Demo-iOS/`, which has been converted to the new API.

NOTE: There is an FAQ at the end of this document.

## Setup

* Remove the CouchbaseLite.framework and CouchCocoa.framework references from your project.
* Add the newer CouchbaseLite.framework built from the `public-api` branch.

## Grunt-Work

The biggest changes are:

* You need to `#import <CouchbaseLite/CouchbaseLite.h>` instead of `<CouchCocoa/CouchCocoa.h>`.
* The new API uses the namespace prefix `CBL` instead of `Couch`. So for example you need to rename all your uses of `CouchDocument` to `CBLDocument`.

Fortunately I've written a little script that will make these changes for you; it's checked into the root directory of the project and called `CouchToCBL.rb`. Just run it from the command-line and give it the names of all your source files (.h and .m) as parameters. It'll convert the files in place.

Your code isn't ready to compile yet, though! There are some changes you'll need to make by hand.

## Initializing Couchbase Lite

The boilerplate code for initialization has changed. Instead of using `CouchTouchDBServer`, you use `CBLDatabaseManager`, like so:

    // Open the database, creating it on the first run:
    NSError* error;
    CBLDatabase* db = [[CBLDatabaseManager sharedInstance] createDatabaseNamed: @"grocery-sync"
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

    // New Couchbase Lite API:
    NSError* error;
    if (![doc putProperties: props error: &error])
        [self showErrorAlert: @"Couldn't save" error: error];

## Views

There is no more design-document class. Instead you access views through `-[CBLDatabase viewNamed:]`, which returns an instance of the new `CBLView` class. View objects let you set their map/reduce functions, and vend `CBLQuery` objects.

    CBLView* view = [db viewNamed: @"byDate"];
    [view setMapBlock: MAPBLOCK({
        id date = [doc objectForKey: @"created_at"];
        if (date) emit(date, doc);
    }) reduceBlock: nil version: @"1.1"];
    CBLQuery* query = [view query];

## Other Changes

* `CouchServer` becomes `CBLDatabaseManager` (since there really isn't any server involved.)
* `CouchReplication` and `CouchPersistentReplication` are finally unified into a single `CBLReplication` class. All replications are initially created as non-persistent; to make one persistent, set its `persistent` property.

## Anything Else?

If you get confused by anything else that still refuses to compile or run, please ask on the mobile-couchbase Google group. I'll update this document as needed if I forgot any important changes.

## FAQ

#### What's `CBLTouchDBServer`? It's in my source code after I ran the conversion script but the compiler doesn't recognize it.

That's what happens when the old `CouchTouchDBServer` gets run through the Couch—>CBL renamer. It's not a real class name. See the "Initializing Couchbase Lite" section above for details on how to rewrite the initialization code.

#### Can I still use the REST API? I want to run JavaScript code in a UIWebView that talks to Couchbase Lite.

Sure. Just link the `TouchDBListener` framework into your app too. It includes the REST implementation.

#### I want to talk to remote CouchDB servers directly. Can I still use CouchCocoa?

You can link CouchCocoa into your app too; that's part of the reason I changed the name prefix. You'll just need to use different code to talk to remote vs. local databases.

#### I'm looking at a backtrace and I see class names like `CBL_Database`. What's that?

Classes named `CBL_*` are the internal analogues of the public classes. They're separate from the public classes for reasons of modularity, and because it was easier to merge CouchCocoa in that way. Just ignore them.