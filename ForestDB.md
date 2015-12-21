Couchbase Lite 1.1 for iOS and Mac OS now supports Couchbase's new [ForestDB][FORESTDB] storage engine, in addition to SQLite. It still defaults to SQLite, and SQLite will remain the preferred and supported storage engine for a while, until ForestDB has matured.

## Compatibility

ForestDB is of course an entirely different file format from SQLite. Earlier versions of Couchbase Lite cannot read ForestDB database files, nor can current versions of Couchbase Lite for other platforms (until those platforms add ForestDB support.)

Existing database files are not converted, so your SQLite-backed databases will keep using SQLite. Only new local databases will use ForestDB and only if you enable it (see below.)

Note: The file format has absolutely no effect on replication. There are no compatibility issues _replicating_ between clients with different storage engines.

## Choosing a storage engine

Couchbase Lite still defaults to using SQLite; in fact, the ForestDB engine isn't even built into the iOS framework, to save space. To use ForestDB you'll need to link an extra storage library into your iOS app (see below.) After that, you can set the CBLManager property `storageType` to `ForestDB`: this indicates that new databases should use ForestDB storage.

```objc
CBLManager* manager = [CBLManager sharedInstance];
manager.storageType = @"ForestDB";
```

Regardless of this setting, _existing_ databases will always open with the same storage engine that created them. In other words, you only get to choose the format of a database when creating it.

It's also possible to enable ForestDB by setting the user-default `CBLStorageType` to `ForestDB`. (Typically you'd do this in the Xcode scheme editor by adding the arguments `-CBLStorageType ForestDB`.) This can be handy for testing if you want to compare performance, for example.

## Building

In addition to the normal steps to build Couchbase Lite and use it in your project, you will also need to do the following:

1. In your Couchbase Lite XCode project, choose the `CBL ForestDB Storage` target and build it.  In the Report Navigator section of XCode click the latest build result for the `CBL ForestDB Storage` target and find the full path to the built `libCBLForestDBStorage.a` library.
1. Add the library `libCBLForestDBStorage.a` to the project and add it to your iOS app target's "Link Binary With Libaries" build phase. (Note: Mac OS apps don't need to do this, only iOS apps.)  Y
1. Also link the system library `libc++.dylib`. To do that, in the target's Build Phases editor, press the "+" button below the "Link Binary With Libraries" list, then type "libc+" in the filter field of the sheet, then select `libc++.dylib` from the list. (Note: Mac OS apps don't need to do this either.)
1. Build!

### Running Your App

Just run it. It should behave the same way as before, except for the known issues listed below.

## ForestDB Specific Stuff

### Benefits

* Faster (2x to 5x as fast, depending on the operation and data set)
* Better concurrency (writers never block readers)
* Lower RAM footprint (data caches are shared between threads)
* Database compaction is automatic and runs periodically in the background

### Known issues

* Full-text search support is limited: the `fullTextRanking` and `snippets` properties aren't available. (**NOTE:** These have been implemented as of 22 July 2015, and will appear in the 1.2 release.)
* Full-text search is slower than the old implementation.
* Geo-queries are _very_ limited, only supporting point containment.
* Database encryption isn't currently supported, but has been implemented in `master` and is scheduled for the 1.2 release.

### Feedback

If you find bugs that only occur using ForestDB storage, please file them in the [issue tracker][ISSUES] here, but put "ForestDB" in the title so we can tell that you're using it instead of SQLite.

Likewise, if you have problems or want to ask questions, feel free to post to the [mailing list][LIST], but make it clear in your post that you're using ForestDB.

## Possible Problems You Might Have (PPYMH)

**My app crashes on launch with a message `ASSERTION FAILED: CBLManager.storageType is 'SQLite' but no CBL_SQLiteStorage class found`.**  
The SQLite storage class is being dead-stripped by the linker. Add `-ObjC` to "Other Linker Flags" in your app target settings.

**When I build my app I get a lot of linker errors about missing symbols with weird names.**  
You probably forgot to add `libc++.dylib` to your app's linked libraries list in the target build phases.



[FORESTDB]: https://github.com/couchbaselabs/forestdb
[BUILD]: https://github.com/couchbase/couchbase-lite-ios/wiki/Building-Couchbase-Lite
[LIST]: https://groups.google.com/forum/?fromgroups#!forum/mobile-couchbase
[ISSUES]: https://github.com/couchbase/couchbase-lite-ios/issues