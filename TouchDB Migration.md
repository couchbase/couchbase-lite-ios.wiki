## TL;DR

This page describes the API changes from TouchDB (and CouchCocoa) to Couchbase Lite. If you weren't using TouchDB, there's nothing of interest here for you!

Couchbase Lite introduces a new public API. More precisely, it _adds_ a public API: TouchDB didn't have one (in the Objective-C sense), only a REST interface, so you used CouchCocoa to talk to it. Now you don't need CouchCocoa anymore — it's been folded into Couchbase Lite.

The good news: your app will be smaller and faster.
The bad news: you'll need to change some of your code.

### The main things you need to know

* The new API is conceptually almost the same as CouchCocoa's.
* You don't need to link against CouchCocoa anymore, just Couchbase Lite.
* Everything with a `Couch`- prefix now has a `CBL`- prefix. (There's a script that will do most of the renaming for you.)
* All API calls (except replication) are now synchronous; there's no more `RESTOperation`.
* Some other details of the API changed, usually to make them simpler.

## Why Change The API?

CouchCocoa existed before TouchDB, so relying on it made it easier for developers to switch from the old Erlangf-based mobile framework, and it made it easier to build TouchDB initially. But it clearly added complexity to the build process and significant runtime overhead, as every call went through this pipeline:

    app -> CouchDatabase -> RESTOperation -> NSURLConnection -> CFNetwork ->
     -> TDRouter -> TD_Database

With the new API, it's more like:

    app -> CBLDatabase -> CBL_Database

This shaves off a _lot_ of method calls, and also several layers of conversion between Foundation objects and JSON data. Some early-adopter developers have seen big performance improvements as a result. It will also make your app a few hundred kbytes smaller, which is always nice.

We could have kept the class names the same from CouchCocoa, but that would have made it impossible to use Couchbase Lite and CouchCocoa in the same app, which can still be useful for apps that want to talk directly to remote CouchDB servers.

We could have kept the asynchronous call model, but it's a source of runtime overhead and complexity; and a lot of the API calls were only available in synchronous form anyway (because I got lazy while implementing them.) It seems better to go with a simpler synchronous API, and let apps deal with multiprocessing by interacting with the database on a background thread or dispatch queue (which many apps already do with CoreData or SQLite.)

## How To Switch

### 1. Upgrade Build Settings

Download or build CouchbaseLite.framework, and change your target to link against it. (Either overwrite the old framework with the new one, or change the framework path in your build settings.)

Remove CouchCocoa.framework from your target.

If your app needs the internal REST API (i.e. if it accesses the database from a UIWebView, or is written in an interpreted language using an adapter like PhoneGap, Titanium or MonoTouch), then you should also add the CouchbaseLiteListener.framework.

### 2. Rename Stuff

The new API is conceptually the same as the old one, but the name prefix is `CBL` instead of `Couch`. So `CouchDatabase` is now `CBLDatabase`, `kCouchDatabaseChangeNotification` is now `kCBLDatabaseChangeNotification`, etc. Fortunately for you, I've written a small script that will do most of the grunt work for you. It's called `CouchToCBL.rb` and it's in the top level of the Couchbase Lite repository. It takes a list of filenames as parameters, and modifies each file in place, so you run it like this:

    cd /Projects/MyApp/Source    # or wherever your source files are
    /path/to/CouchToCBL.rb *.h *.m

Please make sure you've first committed all files to source control or at least taken a snapshot in Xcode, just in case something goes wrong.

If you're paranoid about running your precious source code through some hacky script, you can do the same task yourself with a global regular-expression search/replace. The two operations are:

    \bCouchCocoa\b      ->	 CouchbaseLite
    \b(k?)Couch([A-Z])  ->   \1CBL\2    or possibly:   $1CBL$2

(Note that some regex implementations use backslashes in replacement patterns, while others use dollar signs.)

### 3. Make Calls Synchronous

As explained above, the new API is synchronous, so you'll need to fix any calls you made to methods that used to be asynchronous.

The easiest case is one where you called an asynchronous method synchronously:

    // CouchCocoa:
    RESTOperation* op = [doc putProperties: props];
    if (![op wait]) {
        [self gotError: op.error];
    }

This just changes to:

    NSError* error;
    if (![doc putProperties: props error: &error]) {
        [self gotError: error];
    }

Here, the `putProperties:` method now returns an error as an "out" parameter, in the common Cocoa convention. Some other methods return the error as the direct return value; look up the method in the class header to see.

Things get a little trickier if you were already taking advantage of the asynchrony instead of blocking until the call completed. For example, let's say you did this:

    // CouchCocoa:
    RESTOperation* op = [doc putProperties: props];
    [op onCompletion: ^{
        if (op.error)
            [self gotError: error];
        else
            [self saveCompleted];
    }];

In this case you move the contents of the `onCompletion` block out to directly after the call:

    NSError *error;
    if (![doc putProperties: props error: &error])
        [self gotError: error];
    else
        [self saveCompleted];

You may have to think carefully about your flow of control, since the lines that were in the `onCompletion:` block will now run _before_ the lines after this snippet, instead of after.

In some cases, making calls synchronous could cause noticeable delays in your app's UI. The solution to this is to move Couchbase Lite calls to a background thread (or dispatch queue). This is a bigger topic and we'll be providing a separate document on how to do it.

### 4. Adapt To Other API Changes

Yes, there are some other things that have changed in the API, as detailed in the next section...

## Other API Changes

Some other changes unrelated to asynchrony have been made to the API, generally to make it simpler — this seemed like a good time to do this, since we're already breaking source compatibility. Many of them are described in the next section.

### CouchTouchDBServer —> CBLManager

It's increasingly inaccurate to call TouchDB a "server", so the new top-level class that manages all the databases is called the Manager.

### Creating Databases

You no longer call `-create` or `-ensureCreated` on a database object. Instead, ask the database manager to create it:

    database = [[CBLManager sharedInstance] createDatabaseNamed: @"grocery-sync"
                                                          error: &error];

Like `-ensureCreated:`, this call succeeds even if the database already exists.
Also please note that unlike CouchDatabase, CBLDatabase is not subclassable anymore. You should prefer using delegation instead of inheritance.

### Replications

There are no longer two confusingly-separate classes for persistent and non-persistent replications. There's only `CBLReplication`. Replications are created as non-persistent by default; to make one persistent, set its `persistent` property:

    NSArray* repls = [db replicateWithURL: url exclusively: YES];
    _pull = repls[0];
    _push = repls[1];
    _pull.continuous = _push.continuous = YES;
    _pull.persistent = _push.persistent = YES;

Replication is the one operation that's still asynchronous, since it commonly takes long enough that you don't want to block on it.

### CouchDesignDocument —> CBLView

Couchbase Lite doesn't really use design documents; the `CouchDesignDocument` class was a holdover from the 1st generation Erlang implementation. Instead, views are represented as `CBLView` objects that are vended by the database:

    CBLView* view = [db viewNamed: @"byDate"];
    [view setMapBlock: MAPBLOCK({
        id date = [doc objectForKey: @"created_at"];
        if (date) emit(date, doc);
    }) reduceBlock: nil version: @"1"];

    CBLLiveQuery* query = [[view query] asLiveQuery];

The methods for defining validation and filter functions are now in `CBLDatabase` too.

### Bulk updates —> transactions

If you're updating or creating a lot of documents at the same time, it's much more efficient to do it in one call to the database, because a SQLite transaction is pretty expensive. The old way to do this was by calling `-[CouchDatabase putChanges:toRevisions:]`, which was tricky to use because you had to give it some fiddly arrays of dictionaries.

The new bulk update mechanism is a whole lot simpler. You just do your updates via the normal individual API calls, but wrap them inside a block passed to an `-inTransaction:` method. For example, let's say we have an array of `CBLDocument` objects in `obsoleteDocs` and we want to delete all of them:

    __block NSError* error = nil;
    BOOL ok = [db inTransaction: ^{
        for (CBLDocument* doc in obsoleteDocs) {
            if (![doc deleteDocument: &error]
                return NO;
        }
        return YES;
    }];
    if (!ok)
        [self saveFailed: error];

The block must return `YES` (to commit the transaction) or `NO` (to roll it back). Rolling back the transaction will cause _all_ of its changes to be undone. The same value is returned as the result of `-inTransaction:` itself.

Even though the block-based call looks like the `onCompletion:` calls from the CouchCocoa API, it's _not_ asynchronous. By the time `-inTransaction:` returns, the block will already have completed.

### Other changes?

There are probably other changes I haven't remembered to write down here. Hopefully a quick look at the headers will make it pretty clear what's changed and how to adapt to it. If not, please ask on the mobile-couchbase mailing list and we'll clue you in.


## FAQ

#### Can I still use the REST API? I want to run JavaScript code in a UIWebView that talks to Couchbase Lite.

Sure. Just link the `CouchbaseLiteListener` framework into your app too. It includes the REST implementation.

#### I want to talk to remote CouchDB servers directly. Can I still use CouchCocoa?

You can link CouchCocoa into your app too; that's part of the reason I changed the name prefix. You'll just need to use different code to talk to remote vs. local databases.

#### I'm looking at a backtrace and I see class names like `CBL_Database`. What's that?

Classes named `CBL_*` are the internal analogues of the public classes. They're separate from the public classes for reasons of modularity, and because it was easier to merge CouchCocoa in that way. Just ignore them.
