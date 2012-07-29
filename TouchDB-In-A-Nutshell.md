# TouchDB In A Nutshell

by [Jens Alfke](mailto:jens@couchbase.com)

## Introduction

TouchDB is a lightweight database library, ready to be linked into mobile and desktop apps. In this way it's similar to the ubiquitous [SQLite][SQLITE]. (In fact, it's actually built on top of SQLite.) But TouchDB is based on the same architecture as [Apache CouchDB][COUCHDB], which gives it a number of good features:

 * It supports **replication** with CouchDB-compatible database servers.  This gives your app best-of-breed sync capabilities. Not only can the user's data stay in sync across multiple devices, but multiple users' data can be synced together.
 * It supports **low-latency** and even **offline** access to data. In contrast with the frequent network request/response cycle of a traditional networked app, you work primarily with local data. This means your app remains responsive whether it's on WiFi, or a slow cell network, or even completely offline. The user can even modify data while offline, and it'll be synced to the server as soon as possible.
 * It supports **peer-to-peer** replication too -- by adding an extra HTTP listener component, your app can accept connections from other devices running TouchDB and exchange data with them.
 * It's **schemaless**. (The somewhat-misleading buzzword for this is "NoSQL".) This means that you don't have to define a rigid data layout beforehand, and later go through complex migrations if you need to update it. Data layout is somewhat freeform, and records (called "documents") can have different structures. A sophisticated map/reduce query engine lets you perform efficient queries, even on large data sets, regardless of how you structure your documents' data.
 * It's **JSON-based**. Every document/record is a JSON object consisting of freeform key/value pairs. The values can contain arrays or even nested objects. (If you're familiar with Cocoa's property-list format, JSON is almost identical.) This lets you structure your data in a way that's natural to your app, without having to deal with complex data normalization or joins.
 * It gives you a **choice of APIs**. There are high-level object-oriented APIs that integrate with your app framework (CouchCocoa on iOS and Mac OS, Ektorp on Android.) These APIs can map database documents to your own object model, or let you work directly with JSON structures, or both. Or apps based on Web technologies like PhoneGap can interact with TouchDB by calling a CouchDB-compatible REST API from JavaScript.
 * It's **open**. TouchDB is open-source, as is CouchDB. The replication protocol is documented. You can use a hosted server or run your own. This is in contrast to similar technologies like iCloud, DropBox and Simperium.

## TouchDB's Data Model

<table frame="box" style="float:right; margin-left=24pt;">
<caption><b>TouchDB vs. SQL Database Terminology</b></caption>
<tr><th>SQL Term 		</th><th> TouchDB Term</td></th></tr>
<tr><td>Database		</td><td> Database</td></tr>
<tr><td>Table			</td><td> Document type<br/>(informal)</td></tr>
<tr><td>Row			</td><td> Document</td></tr>
<tr><td>Primary key	</td><td> Document ID</td></tr>
<tr><td>Index			</td><td> View</td></tr>
<tr><td>Transaction	</td><td> MVCC</td></tr>
<tr><td>Query			</td><td> GET or view query</td></tr>
<tr><td>SELECT		</td><td> GET</td></tr>
<tr><td>INSERT		</td><td> POST</td></tr>
<tr><td>UPDATE		</td><td> PUT</td></tr>
<tr><td>DELETE		</td><td> DELETE</td></tr>
</table>

Trust me, TouchDB's API will make much more sense if you understand how it represents your data. If you already know CouchDB you can safely skip this, but if your database knowledge is based on SQL, or key-value stores like Berkeley DB, you'll find that it's different from what you're used to -- as you'll see, it's sort of like each of those, and sort of like a version control system like Git, and sort of like a web server.

Note: Everything in this section applies equally to CouchDB.

### Documents

TouchDB is a **document** database. Partly this is just terminology, but a document really is different from a SQL database row. It has a much more flexible data format; it generally contains all the information about a data entity (including compound data) rather than being normalized across tables; and it can have arbitrary-sized binary attachments.

A document is a JSON object (aka 'dictionary') consisting of arbitrary key/value pairs. There's no schema: every document can have its own individual set of keys, although almost all databases adopt one or more informal schemas.

Whatever its contents, though, every document has a magic property called `_id`. This is the **Document ID**, its unique identifier in its database -- it's very much like a SQL "primary key", except that primary keys are usually integers while document IDs are strings (they're most commonly long [Universally Unique IDs][UUID], but can be anything you want.)

A TouchDB **database** is mostly just a bag of documents, and serves as a namespace to look them up by their unique document IDs. In this way TouchDB is rather similar to Berkeley DB and its relatives like Kyoto Cabinet and the HTML 5 data store. It supports the typical [CRUD][CRUD] (Create, Read, Update, Delete) operations.

### Revisions

One significant difference from other databases is document **versioning**. TouchDB, like CouchDB, uses a technique called [Multiversion Concurrency Control][MVCC] (MVCC) to manage conflicts between multiple writers. This is exactly the same technique used by version-control systems like Git or Subversion, and by WebDAV. Every document has an additional magic field called `_rev`, for "revision ID". This is assigned automatically when the document is saved -- every time it's updated, it gets a different and unique revision ID.

The tricky bit is that, in order to save an update to an existing document, _you have to include its current revision ID_. If the revision ID you provide isn't the current one, the update is rejected. When this happens, it means some other client snuck in and updated the document before you; so you'll need to fetch the new version, merge in any changes, incorporate the newer revision ID, and try again.

Yes, this is just like when you find someone else beat you by committing a patch to `foo.c` while you were working on your own. Or if you've used [WebDAV][WEBDAV], it's _exactly_ like getting a 409 Conflict response when the `If-Match:` condition in your `PUT` request fails, because TouchDB's REST API also uses Etags and the 409 status code.

And there's another way in which TouchDB is like a version control system: it remembers a document's revision history (the list of previous revision IDs) and even caches the content of obsolete revisions. If a revision is cached, you can get its contents by passing its revision ID along with the document ID when you GET the document.

This is a very misunderstood feature: it does _not_ mean that TouchDB is a real version control system, nor that you can safely take advantage of this feature in your application (for example, to store the revision history of pages in a wiki.) The inconvenient truth is that the old revisions literally are just _cached_ -- they are periodically thrown away when the database is compacted, and they're never replicated (q.v.). They're not there to use in your data model, they're there to help with resolving conflicts during replication, a topic I'll get to later.

### Views And Queries

Querying is probably the hardest thing about TouchDB for SQL jockeys to get used to. In SQL you use a complex query language to specify exactly what data you want, then run the query and get back the data. In TouchDB it's more of a two-stage process, based on a popular technique called "map/reduce". 

First you define a **view** that uses a _map function_ to extract information out of every document. The map function is written in the same language as your app -- most likely Objective-C or Java -- so it's very flexible. The result of applying the map function to the database is an ordered set of key/value pairs -- for example, a map function might grind through an address-book database and produce a set of mappings from names to phone numbers. The view's output is stored persistently in the database and updated incrementally as documents change. It's very much like the type of index a SQL database creates internally to optimize queries.

The second step is querying the view to get actual data. You give a range of keys, and get back all the key/value pairs in that range, sorted by key. Optionally, you can use the views "reduce" function to aggregate values together, or group matching values into one. It's very simple compared to the baroque possibilities of SQL `SELECT` statements -- the power of views comes both from the flexibility of the map and reduce functions, and from the ability to use compound (array) keys to sort the results in interesting ways.

Remember: a view is not a _query_, it's an _index_. Views are persistent, and need to be updated (incrementally) whenever documents change, so having large numbers of them can be expensive. Instead, it's better to have a smaller number of views that can be queried in interesting ways.

### The Changes Feed

TouchDB provides a mechanism to track changes to a database. It's based on _sequence numbers_, which are consecutive serial numbers assigned to document updates. The database's **changes feed** is a query that returns metadata about all document updates that have occurred since a given sequence number. The client can then remember the latest sequence number reported in the feed, and the next time it fetches the feed it passes in that sequence number so it can get only the new changes. (There's also a mechanism to leave the feed running and be notified of all new changes in real time.)

### Replication

At a high level, replication is simply a matter of finding all the changes that have been made to the source database since the last replication, fetching them, and applying them to the target database. The first step uses the source's changes feed, passing in a sequence number checkpointed from the previous replication; after all the updates are applied, the checkpoint is updated to the latest sequence number from the source.

Since replication uses document IDs to identify matching documents, it implicitly assumes that both databases share the same document-ID namespace. (And if they didn't for some reason, they will afterwards, whether or not that was intended!) This is why universally unique IDs (UUIDs) are so popular as document IDs: they pretty much guarantee that new documents created on different servers will be distinct. Other naming schemes like serial numbers or timestamps might cause unintentional ID collisions.

Replication is basically unidirectional. A replication from a remote to a local database is called a "pull"; from a local to a remote database is called a "push". Bidirectional replication, or "sync", is done by configuring both a pull and a push between the same two databases.

Although any one replication involves only two databases, it's possible to set up chains of replications between any number of databases. This creates a directed graph, with databases as nodes and replications as arcs. Many topologies are possible, from a "star" with one master database and a number of replicas, to a mesh network where changes made at any node eventually propagate to all the others.

#### Conflicts

One important aspect of replication is the way it deals with conflicts. A database prevents local conflicts in a document by using multiversion concurrency control: an attempt to add a conflicting change to a document is rejected. However, there's no way to enforce this across multiple independent databases on different servers and devices. (Well, there are ways, but they involve distributed locking, which scales very poorly and doesn't support offline clients at all.) The result is that the same document (as identified by its ID) can be updated with different data on different instances of TouchDB or CouchDB. The conflict probably won't be detected until one database replicates to the other. What happens then? It's too late to prevent the conflict. And TouchDB itself doesn't know how to reconcile it by merging the two documents together; that requires knowledge of the application schema. What it does instead is simply keep both revisions, and leave it up to the application to review them and merge them together later.

It's actually not obvious that both revisions are present; when the app GETs a document by its ID, it would be confusing if it got two copies! Instead, TouchDB somewhat arbitrarily chooses one revision as the "winner" (it's the one whose revision ID is lexicographically higher) and treats that one as the document's default value. However, there are API calls to detect the conflict state and to fetch the document's revision tree, which really is a tree now that it's branched. The application can then fetch the "losing" revision by its revision ID, compare the two, and then update the document with the appropriate merged contents, resolving the conflict.

### More Information

Since TouchDB's data model, to the extent described above, is identical to CouchDB's, you can learn more about it by reading about CouchDB. At this time the best introduction is [_CouchDB: The Definitive Guide_][GUIDE], which is available in book form from O'Reilly or online for free.

## The REST API

TouchDB's intrinsic API, like CouchDB's, is based on HTTP and follows the architectural style known as REST (Representational State Transfer), in which resources identified by URLs act as "objects" and the basic HTTP verbs act as "methods". This maps very well to the fundamental create / read / update / delete (CRUD) operations of a database. It's also similar to the read-write extension of HTTP, [WebDAV][WEBDAV].

I won't go into the exact details of the API, because it's not normally used by mobile or desktop applications: instead they use a more convenient native CouchDB wrapper API such as CouchCocoa on iOS/Mac OS, or Ektorp on Android. However, the principles of it are useful to know.

1. **Everything has a URL.** Databases, documents and attachments all have their own URLs. And the URLs form a hierarchy, using the IDs as components of the path. So for example, the URL `touchdb:///mydb/doc1/readme.txt` refers to the attachment `readme.txt` of the document `doc1` in the database `mydb`. (Revisions have URLs too, but they're not quite as clean: to name a specific revision of a document, a `?rev=` query parameter is added.)
2. **PUT and POST create documents.** A PUT to the URL of a nonexistent document creates it. A POST to a database URL creates a new document with a randomly-generated UUID for its ID.
3. **GET reads a document.** A GET of a document's URL returns the current revision in JSON form, including its current revision ID in the `_rev` property. A `?rev=` query parameter can be added to access a specific revision.
4. **PUT updates a document.** But as described above, the new document body needs to include an `_rev_` property that matches the document's _current_ revision (the same property value that came back from a GET), otherwise it'll be rejected as a conflict.
5. **DELETE deletes a document.** Just like a PUT, it needs to supply the current `_rev` or it'll be rejected.

There's a lot more to the API, from creating databases to accessing special metadata to defining views, but it's largely irrelevant unless you want to use REST directly.

[COUCHDB]: http://couchdb.apache.org
[SQLITE]: http://sqlite.org
[UUID]: http://en.wikipedia.org/wiki/Uuid
[CRUD]: http://en.wikipedia.org/wiki/Create,_read,_update_and_delete
[MVCC]: http://en.wikipedia.org/wiki/Multiversion_concurrency_control
[GUIDE]: http://guide.couchdb.org
[WEBDAV]: http://en.wikipedia.org/wiki/Webdav