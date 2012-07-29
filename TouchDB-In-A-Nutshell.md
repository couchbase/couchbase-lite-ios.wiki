# TouchDB In A Nutshell

by [Jens Alfke](mailto:jens@couchbase.com)

This is a standalone introduction to **[TouchDB][TOUCHDB]**, an embeddable NoSQL database library that's compatible with [Apache CouchDB][COUCHDB]. It doesn't assume any familiarity with CouchDB, just knowledge of writing apps for your platform (iOS or Android). Those who _are_ familiar with CouchdB will want to read section 4, which covers how TouchDB is different.

**THIS DOCUMENT IS INCOMPLETE.** It's under active development (as of late July 2012); new sections are being added and content is being polished. Your feedback is greatly welcomed.

## 1. Introduction

TouchDB is a lightweight database library, ready to be linked into mobile and desktop apps. In this way it's similar to the ubiquitous [SQLite][SQLITE]. (In fact, it's actually built on top of SQLite.) But TouchDB is based on the same architecture as [Apache CouchDB][COUCHDB], which gives it a number of good features:

 * It supports **replication** with CouchDB-compatible database servers.  This gives your app best-of-breed sync capabilities. Not only can the user's data stay in sync across multiple devices, but multiple users' data can be synced together.
 * It supports **low-latency** and even **offline** access to data. In contrast with the frequent network request/response cycle of a traditional networked app, you work primarily with local data. This means your app remains responsive whether it's on WiFi, or a slow cell network, or even completely offline. The user can even modify data while offline, and it'll be synced to the server as soon as possible.
 * It supports **peer-to-peer** replication too -- by adding an extra HTTP listener component, your app can accept connections from other devices running TouchDB and exchange data with them.
 * It's **schemaless**. (The somewhat-misleading buzzword for this is "NoSQL".) This means that you don't have to define a rigid data layout beforehand, and later go through complex migrations if you need to update it. Data layout is somewhat freeform, and records (called "documents") can have different structures. A sophisticated map/reduce query engine lets you perform efficient queries, even on large data sets, regardless of how you structure your documents' data.
 * It's **JSON-based**. Every document/record is a JSON object consisting of freeform key/value pairs. The values can contain arrays or even nested objects. (If you're familiar with Cocoa's property-list format, JSON is almost identical.) This lets you structure your data in a way that's natural to your app, without having to deal with complex data normalization or joins.
 * It gives you a **choice of APIs**. There are high-level object-oriented APIs that integrate with your app framework (CouchCocoa on iOS and Mac OS, Ektorp on Android.) These APIs can map database documents to your own object model, or let you work directly with JSON structures, or both. Or apps based on Web technologies like PhoneGap can interact with TouchDB by calling a CouchDB-compatible REST API from JavaScript.
 * It's **open**. TouchDB is open-source, as is CouchDB. The replication protocol is documented. You can use a hosted server or run your own. This is in contrast to similar technologies like iCloud, DropBox and Simperium.

## 2. TouchDB's Data Model

<table frame="box" align="right">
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

Trust me: TouchDB's API will make much more sense if you understand how it structures its data. If you already know CouchDB you can safely skip this, but if your database knowledge is based on SQL, or key-value stores like Berkeley DB, you'll find that it's different from what you're used to -- as you'll see, it's sort of like each of those, and sort of like a version control system like Git, and sort of like a web server.

Note: Everything in this section applies equally to CouchDB.

### Documents

TouchDB is a **document** database. Partly this is just terminology, but a document really is different from a SQL database row. It has a much more flexible data format; it generally contains all the information about a data entity (including compound data) rather than being normalized across tables; and it can have arbitrary-sized binary attachments.

A document is a JSON object (aka 'dictionary') consisting of arbitrary key/value pairs. There's no schema: every document can have its own individual set of keys, although almost all databases adopt one or more informal schemas.

Whatever its contents, though, every document has a magic property called `_id`. This is the **Document ID**, its unique identifier in its database -- it's very much like a SQL "primary key", except that primary keys are usually integers while document IDs are strings (they're most commonly long [Universally Unique IDs][UUID], but can be anything you want.)

There are some other magic/reserved properties of documents, and their names all start with an underscore. Don't use an underscore prefix for any of your own properties.

### Databases

A TouchDB **database** is mostly just a bag of documents, and serves as a namespace to look them up by their unique document IDs. In this way TouchDB is rather similar to Berkeley DB and its relatives like Kyoto Cabinet and the HTML 5 data store. It supports the typical [CRUD][CRUD] (Create, Read, Update, Delete) operations.

Unlike relational databases, TouchDB databases don't contain tables. They're not necessary -- tables exist to define a schema for their rows, and TouchDB documents don't have a schema. You can freely put different types of documents, containing different properties appropriate to their types, into the same database. It is very convenient, though, to be able to easily distinguish different types of documents (especially in view functions, _q.v._), so there's an informal convention of using a `type` property whose value is a string identifying the document type.

### Revisions

One significant difference from other databases is document **versioning**. TouchDB, like CouchDB, uses a technique called [Multiversion Concurrency Control][MVCC] (MVCC) to manage conflicts between multiple writers. This is exactly the same technique used by version-control systems like Git or Subversion, and by [WebDAV][WEBDAV]. Every document has an additional magic field called `_rev`, for "revision ID". This is assigned automatically when the document is saved -- every time it's updated, it gets a different and unique revision ID.

The tricky bit is that, in order to save an update to an existing document, _you have to include its current revision ID_. If the revision ID you provide isn't the current one, the update is rejected. When this happens, it means some other client snuck in and updated the document before you; so you'll need to fetch the new version, reconcile any changes, incorporate the newer revision ID, and try again.

Yes, this is just like when you find someone else beat you by committing a patch to `foo.c` while you were working on your own. Or if you've used [WebDAV][WEBDAV], it's _exactly_ like getting a 409 Conflict response when the `If-Match:` condition in your `PUT` request fails — because TouchDB's REST API also uses Etags and the 409 status code.

And there's another way in which TouchDB is like a version control system: it remembers a document's revision history (the list of previous revision IDs) and even caches the content of obsolete revisions. If a revision is cached, you can get its contents by passing its revision ID along with the document ID when you GET the document.

This is a very misunderstood feature: it does _not_ mean that TouchDB is a real version control system, nor that you can safely take advantage of this feature in your application (for example, to store the revision history of pages in a wiki.) The inconvenient truth is that the old revisions literally are just _cached_ -- they are periodically thrown away when the database is compacted, and they're never replicated (q.v.). They're not there to use in your data model, they're there to help with concurrency and resolving conflicts during replication, a topic I'll get to later.

### Views And Queries

Querying is probably the hardest thing about TouchDB for SQL jockeys to get used to. In SQL you use a complex query language to specify exactly what data you want, then run the query and get back the data. In TouchDB it's more of a two-stage process, based on a popular technique called "[map/reduce][MAPREDUCE]". 

First you define a **view** that uses a _map function_ to extract information out of every document. The map function is written in the same language as your app -- most likely Objective-C or Java -- so it's very flexible. The result of applying the map function to the database is an ordered set of key/value pairs -- for example, a map function might grind through an address-book database and produce a set of mappings from names to phone numbers. The view's output is stored persistently in the database and updated incrementally as documents change. It's very much like the type of index a SQL database creates internally to optimize queries.

The second step is querying the view to get actual data. You give a range of keys, and get back all the key/value pairs in that range, sorted by key. Optionally, you can use the view's "reduce" function to aggregate values together, or group matching values into one. It's very simple compared to the baroque possibilities of SQL `SELECT` statements -- the power of views comes both from the flexibility of the map and reduce functions, and from the ability to use compound (array) keys to sort the results in interesting ways.

Remember: a view is not a _query_, it's an _index_. Views are persistent, and need to be updated (incrementally) whenever documents change, so having large numbers of them can be expensive. Instead, it's better to have a smaller number of views that can be queried in interesting ways.

[Note: One difference from CouchDB is that CouchDB map/reduce functions are written in JavaScript, or sometimes in Erlang, and their source code is stored in a "design document" in the database. TouchDB doesn't include an interpreter, so it instead uses native functions, which of course don't make sense to store in the database itself.]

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

## 3. The REST API

TouchDB's intrinsic API, like CouchDB's, is based on HTTP and follows the architectural style known as REST (Representational State Transfer), in which resources identified by URLs act as "objects" and the basic HTTP verbs act as "methods". This maps very well to the fundamental create / read / update / delete (CRUD) operations of a database. It's also similar to the read-write extension of HTTP, [WebDAV][WEBDAV].

I won't go into the exact details of the API, because it's not normally used by mobile or desktop applications: instead they use a more convenient native CouchDB wrapper API such as CouchCocoa on iOS/Mac OS, or Ektorp on Android. However, the principles of it are useful to know.

One interesting difference is at the very top level of the URLs: the scheme itself. CouchDB of course uses the `http:` or `https:` schemes. TouchDB doesn't communicate with your app over HTTP sockets because it's already built into the app; instead it fakes it by registering a custom `touchdb:` scheme. As long as your app uses the platform-standard URL access API (`NSURLConnection` on iOS or Mac OS), it can make HTTP request using this scheme instead of `http:` and they'll be routed directly to the TouchDB thread.

1. **Everything has a URL.** Databases, documents and attachments all have their own URLs. And the URLs form a hierarchy, using the IDs as components of the path. So for example, the URL `touchdb:///mydb/doc1/readme.txt` refers to the attachment `readme.txt` of the document `doc1` in the database `mydb`. (Revisions have URLs too, but they're not quite as clean: to name a specific revision of a document, a `?rev=` query parameter is added.)
2. **PUT and POST create documents.** A PUT to the URL of a nonexistent document creates it. A POST to a database URL creates a new document with a randomly-generated UUID for its ID.
3. **GET reads a document.** A GET of a document's URL returns the current revision in JSON form, including its current revision ID in the `_rev` property. A `?rev=` query parameter can be added to access a specific revision.
4. **PUT updates a document.** But as described above, the new document body needs to include an `_rev_` property that matches the document's _current_ revision (the same property value that came back from a GET), otherwise it'll be rejected as a conflict.
5. **DELETE deletes a document.** Just like a PUT, it needs to supply the current `_rev` or it'll be rejected.

There's a lot more to the API, from creating databases to accessing special metadata to defining views, but it's largely irrelevant unless you want to use REST directly. If you want to know the details, the [API reference][RESTAPI] on the CouchDB wiki is the best place to dive in (or if you're the toe-dipping type, the aforementioned ][GUIDE] covers much of it in tutorial style.)

## 4. How TouchDB Differs From CouchDB

This section is only for those who are already familiar with CouchDB and want to know what _isn't_ the same.

**Native map/reduce/etc. functions.** To make it as lightweight as possible, TouchDB doesn't come with a JavaScript interpreter. For this reason the functions that normal live as source code in a design document are instead implemented as native callbacks (blocks in Objective-C). Since they aren't stored in the database, they have to be registered at startup time. But on the plus side, they are _really_ fast.

**No list or show functions, or rewrite handlers.** These are mostly only useful for using CouchDB as a web-app server (CouchApps). TouchDB is designed for apps with native UIs.

**No multi-user features.** There's no `_users` database or `_security` objects, since requests are coming directly from your app. Similarly, no login mechanisms like `_session` and `_oauth`. (The listener library does have an API to authenticate incoming requests, but it's currently very simplistic.)

**No admin interfaces.** TouchDB is missing several of the CouchDB REST APIs for server management, such as `_config`, `_log`, `_restart`, `_stats`.

**Embedded, not server.** CouchDB is a server, running in a separate process and taking requests over TCP sockets. TouchDB is a library linked into an app, running as a thread and taking requests by inter-thread messaging. (It _looks_ as though the requests go through HTTP connections, but that's a convenient fiction for compatibility; there are no sockets involved.) There is an add-on listener library you can use to enable TouchDB to accept requests over a socket, but it's intended for P2P replication, not really for external clients.

## 5. Adding TouchDB To Your App

Assuming you're ready to start using TouchDB, here's how to get started.

### iOS or Mac OS

#### Adding the frameworks

 1. Obtain the `TouchDB.framework`:
   1. Download the [latest release][RELEASES_IOS].
   2. Move the downloaded `TouchDB` folder wherever you'd like to keep it.
   3. Open the subfolder for your platform — iOS or Mac OS.
 2. Drag `TouchDB.framework` from that subfolder into the file list of your app's project window. (I recommend adding it to the "Frameworks" group, but it's not necessary.)
 3. In the window that appears, make sure the checkbox next to your app's target is checked.
 4. Repeat the above steps with [`CouchCocoa.framework`][CC] — this is the Objective-C API to TouchDB.
 5. For an **iOS** target:
   1. Go to the "Build Settings" tab of your app target's settings.
   2. Find the "Other Linker Flags" row in the "Linker" section, and add the flag `-ObjC`. (Note the capitalization.)
   3. Go to the "Build Phases" tab of the app target's settings.
   4. In the "Link Binary with Libraries" section, click the plus button and add `CFNetwork.framework`, `Security.framework`, `SystemConfiguration.framework`, `libsqlite3.dylib` and `libz.dylib`.
 6. Or for a **Mac OS** target, you'll need to make sure the framework is copied into your app's bundle:
  1. To to the "Build Settings" tab of your app target's settings.
  2. In the "Linker" section, edit "Runpath Search Paths" and add the path "`@loader_path/../Frameworks`".
  1. Now switch to to the "Build Phases" tab.
  2. Press the "Add Build Phase" button at the bottom of the window and create a new "Copy Files" phase.
  3. Set the phase's destination to "Frameworks".
  4. Press the "+" button below the phases' file list and select TouchDB.framework and CouchCocoa.framework to add them.
 7. Build your app to make sure there are no errors.

(For more details, and for a description of how to check out and build TouchDB from source, consult the [wiki page][BUILDING].)

#### Initializing TouchDB in your app

Now you're ready to write code. The first step is to initialize TouchDB, probably in your application delegate's `applicationDidFinishLaunching` method. First add the necessary import directive:

    #import <CouchCocoa/CouchCocoa.h>

Then add the following to the `applicationDidFinishLaunching` method:

    CouchTouchDBServer* server = [CouchTouchDBServer sharedInstance];
    if (server.error) [self failed: server.error];
    self.database = [server databaseNamed: @"my-database"];  // db name must be lowercase!
    NSError* error;
    if (![self.database ensureCreated: &error]) [self failed: error];

* The call to `[self failed:]` is a placeholder for your actual error handling/reporting code -- if TouchDB is crucial to your app, you may have no option but to put up a fatal-error alert and then exit.
* This code creates a database named `my-database`. The name's not very important, but you'll probably want to personalize it anyway. Be aware that TouchDB does _not_ allow uppercase letters in database names: legal characters are lowercase letters, digits, and any of `_$()+-/`.
* The `CouchDatabase` object representing the database is stored into a `database` property of the app delegate. You'll need to declare and synthesize this property in the usual way.

### Android

(TBD)


[TOUCHDB]: http://touchdb.org
[COUCHDB]: http://couchdb.apache.org
[SQLITE]: http://sqlite.org
[UUID]: http://en.wikipedia.org/wiki/Uuid
[CRUD]: http://en.wikipedia.org/wiki/Create,_read,_update_and_delete
[MVCC]: http://en.wikipedia.org/wiki/Multiversion_concurrency_control
[GUIDE]: http://guide.couchdb.org
[WEBDAV]: http://en.wikipedia.org/wiki/Webdav
[MAPREDUCE]: http://en.wikipedia.org/wiki/MapReduce
[RESTAPI]: http://wiki.apache.org/couchdb/Complete_HTTP_API_Reference
[RELEASES_IOS]: https://github.com/couchbaselabs/TouchDB-iOS/downloads
[CC]: https://github.com/couchbaselabs/CouchCocoa
[BUILDING]: https://github.com/couchbaselabs/TouchDB-iOS/wiki/Building-TouchDB
