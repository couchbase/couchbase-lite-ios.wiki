# ForestDB

## tl;dr

We could move Couchbase Lite off of SQLite and onto [ForestDB][FORESTDB]. ForestDB is a new low-level key/value storage library. It's in the same venerable family as Berkeley DB, Tokyo Cabinet and our own CouchStore, but it's got some interesting optimizations. (In particular, it's said to be optimized for SSDs.)

**Pluses:**
* Faster, both because there won't be layers of SQL evaluation in the way, and because ForestDB is more modern than SQLite's own B-tree engine.
* Smaller code size on future embedded platforms that don't already include SQLite.
* Ends the awkwardness of our NoSQL database being layered on top of a SQL database.

**Minuses:**
* Significant development work to recreate the kinds of querying we currently do with high-level `SELECT` statements, using low-level B-tree calls.
* Larger code size on existing platforms, because we have to add ForestDB and the extra code from the previous bullet point.
* ForestDB has not received as much testing as SQLite, so it might not be as stable or reliable.

## Design

### Overview

ForestDB is very similar to CouchStore. It offers a single key/value namespace, where keys and values are blobs. Each value can have a small amount (~1kb?) of associated metadata that can be read without having to load the value. There are two indexes: one by key, the other by sequence number.

Also like CouchStore, the file is append-only. This makes it fast to update, and robust to crashes, but requires periodic compaction.

### Main Database

The database itself can be stored in one ForestDB file. Keys are document IDs. Values contain both the document's current JSON and its revision history (as in the Sync Gateway.)

The database should store the bodies of recent revisions, i.e. those added since the latest compaction. We can do this efficiently by taking advantage of the append-only nature of the database. The history data for a recent revision can point to the offset in the database file of the obsolete value that stores its body. During compaction, when the current value is copied into the new file, these back-pointers are cleared.

Basic CRUD operations are straightforward. So is the `_changes` feed: it just reads from the by-sequence index.

|size|field|
|----|-----|
|4          |JSON length|
|variable   |JSON|
|2          |Number of revision tree nodes|
|variable   |Revision tree nodes|

The first revision tree node is the one corresponding to the current revision (so that's where the current revision ID is stored.)

Each revision tree node looks like:

|size|field|
|----|-----|
|1          |Flags (deleted, has conflict, etc)|
|4          |Index of parent node (-1 if this is a root)|
|8          |File offset of value containing JSON, or 0 if not available|
|1          |RevID length|
|variable   |RevID|

### Views

Every view has its own index, which needs to be stored in its own ForestDB database file. In this file the keys and values are, of course, the ones emitted by the map function. In addition, the metadata for each key should include the ID of the document that emitted it.

The hard part is that, when incrementally updating a view, we have to delete the obsolete keys/values. These are the ones that were emitted by documents that have been updated since the time (sequence) that the index was last updated. I'm not sure how to find these efficiently. The best approach I can think of is:

1. Scan the main database's by-sequence index starting just after the sequence at which the view was indexed, collecting the keys (doc-IDs).
2. Scan the view index, looking at the doc-IDs in the metadata and deleting any key whose doc-ID is one of the ones found in step 1.

[FORESTDB]: https://github.com/couchbaselabs/forestdb
