## Problem

If you download the pre-built Couchbase Lite iOS and drop it into your project as a framework, it's not easy to set breakpoints in the Couchbase Lite iOS or LiteCore code.

This is mainly of interest to core Couchbase developers, but it might also be useful for users who are running into a crash and want to debug further to find out the root cause (which can in some cases speed up bug fixes)

## Steps

This will use the [mobile-training-todo]() sample app as an example app.

1. In your project explorer, go to **Frameworks** and delete CouchbaseLite
1. `git clone` the https://github.com/couchbase/couchbase-lite-ios repo somewhere
1. In the finder, navigate to the `CouchbaseLite.xcodeproj`
1. Drag `CouchbaseLite.xcodeproj` into the mobile-training-todo project (or your own project)
1. You should see something like this

