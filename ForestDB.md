As of Feb 6 2015 (commit dd20d33), the master branch of couchbase-lite-ios supports Couchbase's new [ForestDB][FORESTDB] storage engine, in addition to SQLite. It still defaults to SQLite, and SQLite will remain the preferred and supported storage engine for a while, until ForestDB has matured.

## Compatibility

We've changed the database file format on disk. Databases are upgraded to the new format when first opened. Earlier versions of Couchbase Lite cannot read the new format. This means that **once an app has run with this version of Couchbase Lite, earlier versions of the app can't open its databases anymore**. (It won't get errors; it will just open new empty databases in the old format, so it looks as though the data is lost.)

The file format has absolutely no effect on replication. There are no compatibility issues replicating between clients with different storage engines.

## Choosing a storage engine

Couchbase Lite still defaults to using SQLite; in fact, the ForestDB engine isn't even built into the iOS framework, to save space. To use ForestDB you'll need to link an extra storage library into your iOS app (see below.) After that, you can set the CBLManager property `storageType` to `ForestDB`: this indicates that new databases, and databases being converted from the old format, should use ForestDB storage.

```objc
CBLManager* manager = [CBLManager sharedInstance];
manager.storageType = @"ForestDB";
```

Regardless of this setting, _existing_ new-format databases will always open with the same storage engine that created them. In other words, you only get to choose the format of a database when creating or upgrading it.

It's also possible to enable ForestDB by setting the user-default `CBLStorageType` to `ForestDB`. (Typically you'd do this in the Xcode scheme editor by adding the arguments `-CBLStorageType ForestDB`.) This can be handy for testing if you want to compare performance, for example.

## Building

### Getting the framework

We don't have any precompiled builds, so follow the [build instructions][BUILD]. If you get build errors, the most likely cause is that you didn't update the submodules. Make sure you've run `git submodule update --init --recursive` (_after_ the `checkout` command.)

The `libCBLForestDBStorage.a` library will be in the archive under `Products/usr/local/lib`.

### Putting It In Your App

1. Replace the regular CouchbaseLite.framework in your app with the one you just built.
2. Add the library `libCBLForestDBStorage.a` to the project and make your app target link it. (Note: Mac OS apps don't need to do this, only iOS apps.)
3. Also link the system library `libc++.dylib`. To do that, in the target's Build Phases editor, press the "+" button below the "Link Binary With Libraries" list, then type "libc+" in the filter field of the sheet, then select `libc++.dylib` from the list. (Note: Mac OS apps don't need to do this either.)
4. Build!

If you get a bunch of missing-symbol linker errors, it probably means you forgot step 2 or 3 or added the wrong library.

### Running Your App

Just run it. It should behave the same way as before, except for the known issues listed below.

## ForestDB Specific Stuff

### Benefits

* Faster (2x to 5x as fast, depending on the operation and data set)
* Better concurrency (writers never block readers)
* Lower RAM footprint (data caches are shared between threads)
* Database compaction is automatic and runs periodically in the background

### Known issues

* Full-text search support is limited: the `fullTextRanking` and `snippets` properties aren't available, and it's slower than the old implementation.
* Geo-queries are very limited, only supporting point containment.

### Feedback

If you find bugs that only occur using ForestDB storage, please file them in the [issue tracker][ISSUES] here, but put "ForestDB" in the title so we can tell that you're using this experimental version.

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