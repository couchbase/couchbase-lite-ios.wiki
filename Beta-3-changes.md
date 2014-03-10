Changes from beta 2 to beta 3.

### New Features

* A CoreData adapter is now available. The `CBLIncrementalStore` class lets you use CoreData with Couchbase Lite (instead of SQLite) as its database.
* Persistent replications are no longer supported. (They were only marginally useful, but confusing to understand and greatly complicated the replicator implementation.) Most apps create their replications at launch time; if you do so, just remove the line that set the `.persistent` property and you'll be fine.
* Map blocks can now determine the sequence number of a document by examining the `_local_seq` property of the document dictionary. This can be used to build views that act like changes-feeds.
* CBLQuery's `.startKeyDocID` and `.endKeyDocID` properties now work. (These are mostly used when implementing pagination to return a large result set in chunks.)

### Performance improvements

* The replicator now uses WebSockets to receive the continuous changes feed from the Sync Gateway. This should improve the performance of pull replications.
* The replicator and Sync Gateway now GZip-compress a lot of their traffic, which saves bandwidth.
* `CBLDatabase.lastSequenceNumber` is a lot faster to determine now.

### API Changes

#### CBLDatabase

* Renamed `-replicationToURL:` to `-createPushReplication:`.
* Renamed `-replicationFromURL:` to `-createPullReplication:`.
* Removed `-replicationsWithURL:exclusively:`

#### CBLJSONEncoding

(This is a protocol that can be implemented by custom classes acting as CBLModel property values.)

* Added `-setOnMutate:` to support mutable state. See API docs for details.

#### CBLManager

* Added `.customHTTPHeaders`.
* Removed `CBLManagerOptions.noReplicator` which is no longer necessary, without persistent replications.
* Removed `-startPersistentReplications`.
* Renamed `CBLVersionString()` to `CBLVersion()`.

#### CBLModel

* Added `-revertChanges`, which removes any unsaved changes, restoring the model to the state from the document.
* Added `-propertiesToSaveForDeletion`, which is analogous to `-propertiesToSave` but called when the document is deleted. Subclasses can override this to add custom properties to deletion revisions.

#### CBLReplication

* CBLReplication is no longer a subclass of CBLModel (due to the removal of persistent replications.) It's just an NSObject.
* Removed `-init` methods -- you must now create replications using the factory methods in CBLDatabase.
* Removed `.persistent` property.
* Renamed `.error` to `.lastError`.
* Added `-deleteReplication` (replaces `-deleteDocument` inherited from CBLModel.)
* Added `.customProperties`

#### CBLValidationContext

(This is the class of the `context` parameter passed to a validation block.)

* Removed `-allowChangesOnlyTo:` and `-disallowChangesTo:` convenience methods.
* Renamed `-enumerateChanges:` to `validateChanges:`.
