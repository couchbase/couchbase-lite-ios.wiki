A list-in-progress of changes from beta 1 to beta 2.

### New Features

* Experimental support for [[Full Text Search]].
* Experimental support for basic [[Geo Querying]].
* The replicator can now sync specific sets of documents, using the `CBLReplication.doc_ids` property (which already existed but didn't do anything before.)
* Database compaction now "prunes" the oldest revisions once a document's revision history grows beyond a maximum length.
* Pull replications can now optionally poll, by checking the server periodically rather than leaving an open socket connection. (There's no high-level API for this; set the `"poll"` property of a CBLReplication to a numeric value denoting the poll interval in milliseconds.)
* CBLModel now supports all remaining scalar property types (added support for 64-bit integers and 32-bit floats.)
* CBLModel now supports custom object classes as properties, as long as they implement the new `CBLJSONEncoding` protocol.
* Made concurrency more flexible, by allowing Couchbase Lite to run on a dispatch queue and adding a way to call it from any thread.
* Added a double-clickable app version of LiteServ to make it easier to run.
* Support for 64-bit iOS apps (requires a [custom build](https://github.com/couchbase/couchbase-lite-ios/wiki/Building-Couchbase-Lite#64-bit-ios) for now.)

### Performance improvements

* Replications run on a separate background thread now so they won't block the main thread or regular Couchbase Lite operations (except unavoidably while writing to the database.)
* Reduced the latency of pushing or pulling single revisions (by tuning the behavior of CBLBatcher.)
* The pull replicator parses the incoming `_changes` feed incrementally, so it can start processing changes sooner.
* Significant speedups to SQLite database access.

### API Changes

There's a separate page detailing the [[Beta 2 API Changes]].

### API Additions

#### CBLDatabase

* Added `existingDocumentWithID:`. Unlike `documentWithID:` this method immediately loads the document from the database, and returns `nil` if no such document exists.
* Added `-replaceUUIDs` as a temporary fix for copied databases (see bug #145)
* Added `-replicationToURL:`, `-replicationFromURL:` and `-replicationsWithURL:exclusively:`, which don't automatically start the replication(s). Deprecated the methods these replaced.
* Added `.maxRevTreeDepth` to control the behavior of pruning during compaction (see above).
* Added `-doAsync:` and `-doSync:` to schedule a block to run on Couchbase Lite's thread/queue.
* Added `CBLDatabaseChange` class, used as annotation to the `CBLDatabaseChange` notification to describe the individual document changes.

#### CBLDocument, CBLRevision

* Added `CBLDocument.isGone` and `CBLRevision.isGone`, denoting that a document is no longer available because it was removed from the server-side channels the user has access to.
* Added `CBLRevision.propertiesAreAvailable`, to detect revisions whose contents have been lost by compaction,
or which were never downloaded by a pull replication.
* Added `-[CBLNewRevision saveAllowingConflict:]`, for resolving (or creating) conflicts.

#### CBLJSON

* Added base64 conversion utilities, `+base64StringWithData:` and `+dataWithBase64String:`.

#### CBLListener

* Added `.URL`, to get the URL at which to connect to the listener.

#### CBLManager

* Added `+enableLogging`, to turn logging on/off programmatically.
* Added `-startPersistentReplications` method to give explicit control over when to start persistent replications.
* Added `.dispatchQueue` to allow Couchbase Lite to be scheduled on a GCD dispatch queue rather than a thread.

#### CBLQuery

* Added `.allDocsMode` to configure what `-queryAllDocuments` queries return. (This replaces the `.includeDeleted` property.) This allows for finding conflicted documents. `CBLQueryRow.conflictingRevisions` indicates the conflicts.
* Added several properties and methods to `CBLQuery` and `CBLQueryRow` for full-text search and geo-queries. (These are in categories, declared in the headers `CBLQuery+FullTextSearch.h` and `CBLQuery+Geo.h`.)
* Added `-[CBLQueryEnumerator reset]`, to restart the enumeration. (This doesn't re-evaluate the query; it just moves the cursor so the next call to `-nextRow` will start from the beginning.)
* Added `CBLQueryEnumerator.stale`, which lets you check whether a query's results are still up-to-date with the database.

#### CBLReplication

* Added `.network`, to configure whether a replication is allowed to run over cell connections.
* `.doc_ids` lets you specify a set of documents to sync (this property existed before but didn't do anything.)

#### CBLRevision

* The `.parentRevision` property is now available for saved revisions, so you can use it to walk up the revision tree to find a revision's ancestors. This is very useful in conflict resolution.