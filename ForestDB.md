Couchbase Lite supports Couchbase's [ForestDB][FORESTDB] storage engine, in addition to SQLite. It still defaults to SQLite, and SQLite will remain the preferred and supported storage engine for a while, until ForestDB has matured. But if you opt in to ForestDB, you'll gain significant performance.

## Compatibility

ForestDB is of course an entirely different file format from SQLite. Versions of Couchbase Lite prior to 1.1 (Mac, iOS) or 1.2 (other platforms) cannot read ForestDB database files.

ForestDB will only be used at all if you enable it at runtime (see below). Even then, by default it's only used for new databases. But you can force existing SQLite-based databases to be converted using a new API call. (This is all documented below.)
>**Note:** The file format has absolutely no effect on replication! There are no compatibility issues _replicating_ between clients with different storage engines.

## Building (iOS, tvOS only)

Couchbase Lite still defaults to using SQLite; in fact, the ForestDB engine isn't even built into the iOS or tvOS frameworks, to save space. To use ForestDB on those platforms you'll need to link an extra storage library into your app.

1. Add the library `libCBLForestDBStorage.a` to your project -- it's found in the release archive along with the framework -- and add it to your iOS app target's "Link Binary With Libaries" build phase.
1. Link the system library `libc++.dylib`. To do that, in the target's Build Phases editor, press the "+" button below the "Link Binary With Libraries" list, then type "libc+" in the filter field of the sheet, then select `libc++.dylib` from the list.

(These steps aren't necessary for Mac OS because that version of the Couchbase Lite framework already has ForestDB built into it.)

## Choosing a storage engine

### For new databases

Just adding the storage engine won't affect the behavior of your app. At runtime, you need to tell the CBLManager you want to use ForestDB, by setting its `storageType` to `"ForestDB"`:

```objc
CBLManager* manager = [CBLManager sharedInstance];
manager.storageType = kCBLForestDBStorage;
```

This setting applies only to _new_ databases. _Existing_ local database files will always open with the same storage engine that created them.

>**Note:** It's also possible to set the `storageType` by setting the user-default `CBLStorageType` to `ForestDB`. (Typically you'd do this in the Xcode scheme editor by adding the arguments `-CBLStorageType ForestDB`.) This isn't useful for a shipping app, but it can be handy during development; for testing if you want to compare performance, for example.

### Upgrading databases to ForestDB

It's possible to upgrade an existing local database file from SQLite format to ForestDB. You can use this option if you have an already-shipping app and want your existing installs to use ForestDB as well as new installs.

To do this, you use an alternate method to open your database, one that allows you to specify a set of options.

```objc
CBLDatabaseOptions *options = [[CBLDatabaseOptions alloc] init];
options.create = YES;
options.storageType = kCBLForestDBStorage;
CBLDatabase* db = [manager openDatabaseNamed:@"my-database"
                                 withOptions:options
                                       error:&error];
```

Setting the options' `storageType` property forces the database to ForestDB format. If it's currently in SQLite format, it will be converted in place before being opened. (The next time, it will just open normally, since it's already ForestDB.)

## ForestDB Specific Stuff

### Benefits

* Faster (2x to 5x as fast, depending on the operation and data set)
* Better concurrency (writers never block readers)
* Lower RAM footprint (data caches are shared between threads)
* Database compaction is automatic and runs periodically in the background

### Known issues

* Full-text search support is limited compared to SQLite's: it doesn't recognize boolean operators like `OR`, and it doesn't support prefix matching via a `*` suffix. It simply extracts the words out of the query string, removes noise words like "the" and suffixes like "-ing", and finds index rows that contain all those words.
* Full-text search is slower than the old implementation.
* Geo-queries are _very_ limited, only supporting point containment.

### Feedback

If you find bugs that only occur using ForestDB storage, please file them in the [issue tracker][ISSUES] here, but put "ForestDB" in the title so we can tell that you're using it instead of SQLite.

Likewise, if you have problems or want to ask questions, feel free to post to the [mailing list][LIST], but make it clear in your post that you're using ForestDB.

## Possible Problems You Might Have (PPYMH)

**When I build my app I get a lot of linker errors about missing symbols with weird names.**  
You probably forgot to add `libc++.dylib` to your app's linked libraries list in the target build phases.

**My app crashes on launch with a message `ASSERTION FAILED: CBLManager.storageType is 'SQLite' but no CBL_SQLiteStorage class found`.**  
The SQLite storage class is being dead-stripped by the linker. Add `-ObjC` to "Other Linker Flags" in your app target settings.

**My app crashes on launch with a message `ASSERTION FAILED: CBLManager.storageType is 'ForestDB' but no CBL_ForestDBStorage class found`.**  
You either didn't add `libCBLForestDBStorage.a` to your project, or it's not added to your app target's set of linked libraries, or the storage class is being dead-stripped by the linker (see previous answer.)


[FORESTDB]: https://github.com/couchbaselabs/forestdb
[BUILD]: https://github.com/couchbase/couchbase-lite-ios/wiki/Building-Couchbase-Lite
[LIST]: https://groups.google.com/forum/?fromgroups#!forum/mobile-couchbase
[ISSUES]: https://github.com/couchbase/couchbase-lite-ios/issues