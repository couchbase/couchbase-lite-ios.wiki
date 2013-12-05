We've gone through an in-depth API review recently, in preparation for implementing a native Java API in the Android version of Couchbase Lite, and in anticipation of other potential languages like C#. This gave us a chance to make some naming simpler and more consistent, and remove some questionably-useful old methods. (We even have a language-neutral [API spec](https://github.com/couchbaselabs/couchbase-lite-api/blob/master/README.md).)

Updating your code to new APIs is never pleasant, but we'll try to make it as smooth as we can. For the time being (in beta 2) the old method and property names are still available, but marked as deprecated. Xcode will issue warnings for these, and the warning messages will tell you what name to use instead.

In a few cases we weren't able to support the old naming, so you'll get unavoidable compile errors and have to update your code immediately. Those changes are marked below with a "💀" icon.

**Note:** This page only describes pre-existing APIs that changed. For a list of _new_ APIs in beta 2, see [[Beta 2 Changes]].

### CBLAttachment

* Removed initializer. You no longer create CBLAttachment objects directly; instead they're created by the `setAttachmentNamed...` methods of CBLModel and CBLNewRevision. 💀
* `body` --> `content`
* `bodyURL` --> `contentURL`
* `updateBody:contentType:error` is deprecated: instead you should explicitly create a new revision and change the content of the attachment in it.

### CBLDatabase

* Added `existingDocumentWithID:`. Unlike `documentWithID:` this method loads the document from the database, and returns nil if no such document exists.
* `untitledDocument` --> `createDocument`
* Removed `cachedDocumentWithID:`.
* Removed `clearDocumentCache`.
* `getLocalDocumentWithID:` --> `existingLocalDocumentWithID:`
* `queryAllDocuments` --> `createAllDocumentsQuery`
* `defineValidation:asBlock:` --> `setValidationNamed:asBlock:`
* `defineFilter:asBlock:` --> `setFilterNamed:asBlock:`
* Validation blocks no longer have a `BOOL` return type; to reject the revision, call `[context reject]` instead of returning `NO`. 💀

### CBLDocument

* `modelObject` is now explicitly required to implement the `CBLDocumentModel` protocol, and the protocol's single method `tdDocumentChanged:` was renamed `CBLDocument:didChange:`. 💀

### CBLManager

* `databaseNamed:error:` --> `existingDatabaseNamed:error:`
* `createDatabaseNamed:error:` --> `databaseNamed:error:`. (Note that unfortunately as a result of these two changes, there is still a `databaseNamed:error:` method, albeit with slightly different semantics, so we can't deprecate or automatically flag your use of it. You'll have to manually change your calls to `databaseNamed:` to `existingDatabaseNamed:`.) 💀

### CBLModel

* `addAttachment:named:` --> setAttachmentNamed:withContentType:content:`. 

### CBLQuery _et al_

* `stale` --> `indexUpdateMode`
* `rows` --> `rows:` (Now takes an "out" `NSError*` parameter.)
* Removed `rowsIfChanged`
* `runAsync:` completion block now takes an additional parameter of type `NSError*` 💀
* Removed `error` (error is now returned via the `run:` method or the async completion block)

#### CBLLiveQuery

* Note: CBLLiveQuery still has a `rows` property even though it was removed from CBLQuery. This is the correct way to get the result of a live query.
* Added `lastError` to get the status of the last query refresh.

#### CBLQueryEnumerator

Added `stale`.
Added `reset`.

#### CBLQueryRow

* `localSequence` --> `sequenceNumber`

### CBLReplication

* `create_target` --> `createTarget`
* `query_params` --> `filterParams`
* `doc_ids` --> `documentIDs`
* `mode` --> `status`
* `error` --> `lastError`
* `completed` --> `completedChangesCount`
* `total` --> `changesCount`

### CBLRevision _et al_

#### <strike>CBLRevisionBase</strike> CBLRevision

* Renamed class `CBLRevision` 💀
* `isDeleted` --> `isDeletion`
* Moved `parentRevision` here from subclass
* Moved `parentRevisionID` here from subclass
* Moved `getRevisionHistory` here from subclass

#### <strike>CBLRevision</strike> CBLSavedRevision

* Renamed class `CBLSavedRevision` 💀
* `newRevision` --> `createRevision`
* `putProperties:error:` --> `createRevisionWithProperties:error:`

#### CBLNewRevision

* `addAttachment:named:` --> `setAttachmentNamed:contentType:content:`

### CBLView

* `removeIndex` --> `deleteIndex`
* `query` --> `createQuery`