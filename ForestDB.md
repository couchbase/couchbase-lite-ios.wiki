The `forestdb` branch of couchbase-lite-ios uses Couchbase's new [ForestDB][FORESTDB] storage engine instead of SQLite. This has a number of benefits:

* Faster (2x to 5x as fast, depending on the operation and data set)
* Better concurrency (writers never block readers)
* Lower RAM footprint (data caches are shared between threads)
* Database compaction is automatic and runs periodically in the background

This is still under development, roughly alpha quality. ForestDB itself has just gone beta. We do plan to switch Couchbase Lite to use ForestDB, but we don't yet have a schedule for when that release will happen.

## Building It

We don't have any precompiled builds, so you'll need to build it yourself. You basically follow the [regular build instructions][BUILD], but after cloning the Git repo, run `git checkout forestdb`.

If you get build errors, the most likely cause is that you didn't update the submodules. Make sure you've run `git submodule update --init --recursive` (_after_ the `checkout` command.)

## Putting It In Your App

1. Replace the regular CouchbaseLite.framework in your app with the one you just built.
2. In your target's Build Phases, add the system library `libc++.dylib`. To do that, press the "+" button below the "Link Binary With Libraries" list, then type "libc+" in the filter field of the sheet, then select `libc++.dylib` from the list. (Note: Mac OS apps don't need to do this, only iOS apps.)
3. Build!

If you get a bunch of missing-symbol linker errors, it probably means you forgot step 2 or added the wrong library.

## Running Your App

Just run it. It should behave the same way as before, except for the known issues listed below.

**IMPORTANT NOTE:** ForestDB uses a different file format from SQLite (of course). The first time the app runs, it will find existing SQLite-based Couchbase Lite databases and migrate them to ForestDB format. **This will remove the old SQLite files.** If you later run the app with regular Couchbase Lite, you'll find that the data is gone. (Of course, that might just mean it gets pulled back down from the server.) If you have data in any app that you need to preserve, make sure it's backed up.

## Known Issues

* Don't use floating-point numbers in keys in views; for arcane reasons, they don't sort correctly.
* Full-text search isn't yet implemented.
* Geo-queries aren't yet implemented.

## Feedback

If you find bugs, please file them in the [issue tracker][ISSUES] here, but put "ForestDB" in the title so we can tell that you're using this experimental version.

Likewise, if you have problems or want to ask questions, feel free to post to the [mailing list][LIST], but make it clear in your post that you're using the ForestDB branch.

[FORESTDB]: https://github.com/couchbaselabs/forestdb
[BUILD]: https://github.com/couchbase/couchbase-lite-ios/wiki/Building-Couchbase-Lite
[LIST]: https://groups.google.com/forum/?fromgroups#!forum/mobile-couchbase
[ISSUES]: https://github.com/couchbase/couchbase-lite-ios/issues
