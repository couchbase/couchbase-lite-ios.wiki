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

Since TouchDB's data model, to the extent described above, is identical to CouchDB's, you can learn more about it by reading about CouchDB. Two books I can recommend are:

*  [_CouchDB: The Definitive Guide_][GUIDE], which is available in book form from O'Reilly or online for free
* [_Getting Started With CouchDB_][GETTINGSTARTED], available from O'Reilly.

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

**No admin APIs.** TouchDB is missing several of the CouchDB REST APIs for server management, such as `_config`, `_log`, `_restart`, `_stats`.

**No Futon.** A Web-based UI to access your raw data seems inappropriate for an app (plus, there's no HTTP listener by default.) If you need to inspect a database during development, there is an unsupported [CouchDBViewer][VIEWER] app for that (it runs on Mac OS but you can use it on an iOS app's databases in the simulator); or since TouchDB uses sqlite to store databases, the command-line `sqlite3` tool can be useful if you know your way around SQL.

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

## 6. Working With Documents In CouchCocoa

CouchCocoa's [CouchDocument][COUCHDOCUMENT] class represents a document. A `CouchDocument` knows its database and document ID, and can cache the document's current contents. The contents are represented as parsed JSON -- an `NSDictionary`, whose keys are `NSString`s and whose values can be any of the classes `NSString`, `NSNumber`, `NSNull`, `NSArray` or `NSDictionary`. (Note that, unlike native Cocoa property-lists, `NSData` and `NSDate` are not supported.)

Full [API documentation of CouchCocoa][COUCHCOCOA_API] is available online.

### Creating A Document

You'll probably create a new document when the user creates a persistent data item in your app, such as a reminder, a photograph or a high score. To save this, you'll construct a JSON-compatible representation of the data, then instantiate a new `CouchDocument` and save the data to it.

Here's an example from Grocery Sync:

	NSDictionary *contents = [NSDictionary dictionaryWithObjectsAndKeys:
								text, @"text",
                                [NSNumber numberWithBool:NO], @"check",
                                [RESTBody JSONObjectWithDate: [NSDate date]], @"created_at",
                                nil];
Next, ask the CouchDatabase (instantiated when you initialized CouchCocoa, remember?) for a new document. This doesn't add anything to the database yet; just like the New command in a typical Mac or Windows app, the document won't be stored on disk until you save some data into it. Continuing from the previous example:

    CouchDocument* doc = [database untitledDocument];

"Untitled" is a little bit of a misnomer, because this document does have an ID already reserved for it. TouchDB just made up a random unique ID (a long string of hex digits.) You can choose your own ID by calling `[database documentWithID: someID]` instead; just remember that it has to be unique, or you'll get a conflict error when you try to save it.

### Saving A Document

Finally save the contents to the document:

    RESTOperation* op = [doc putProperties: contents];
    if (![op wait])
        [self showErrorAlert: @"Couldn't save the new item" forOperation: op];

`RESTOperation` is an object that represents an _asynchronous_ call to TouchDB. CouchCocoa lets you perform most operations either synchronously or asynchronously; the synchronous mode is easier, but asynchronous avoids blocking the main thread. To make the operation synchronous, we add the `wait` call; this will block until the operation completes, and then return `YES` on success or `NO` on failure. If the operation fails, the snippet uses its `error` property to present an alert to the user.

If we'd decided to run the operation asynchronously, the code would look quite similar:

    RESTOperation* op = [doc putProperties:inDocument];
    [op onCompletion: ^{
        if (op.error)
            [self showErrorAlert: @"Couldn't save the new item" forOperation: op];
	}];
    [op start];

The difference is that we set an `onCompletion` handler, a block that will be called later when the operation completes (whether or not it succeeds.) The code that should run in the future goes inside the block; back in the present, we just tell the operation to start and keep going.

(Note: If you've ever used node.js, you'll find this asynchrony very familiar.)

### Reading A Document

If later on you want to retrieve the contents of the document, you'll need to obtain the `CouchDocument` object representing it, then get the contents from that object.

There are two ways to get the `CouchDocument`:

 1. You might know its ID (maybe you kept it in memory, maybe you got it from `NSUserDefaults` or even from a property of another document), in which case you can call `[database documentWithID:]`.
 2. Or you might be iterating the results of a view query (or `allDocument`, which is a special view) in which case you can get it from the `CouchQueryRow`'s `document` property.

Then to get the document's contents, access its `properties` property:

	CouchDocument* doc = [database documentWithID: documentID];
	NSDictionary* contents = document.properties;

Alternatively, you can use the shortcut `propertyForKey:` to get one property at a time:

	NSString* text = [document propertyForKey: @"text"];
	BOOL checked = [[document propertyForKey: @"check"] boolValue];

You might be wondering which of these lines actually hits the database. The answer is that the `CouchDocument` starts out empty and loads its contents on demand, then caches them in memory; so it's the call to `document.properties` in the first example, or the first `propertyForKey:` call in the second example. Afterwards, getting properties is as cheap as a dictionary lookup. (For this reason it's best not to keep references to huge numbers of CouchDocument objects, or you'll end up storing all their contents in memory. Instead, rely on queries to look up documents as you need them.)

### Updating A Document

Updating a document is trivial: You just call `putProperties:` again.

OK, it's not quite that trivial. Remember the dry theoretical discussion of Multiversion Concurrency Control (MVCC) back in section 2? Here's where it gets real. When you update a document, TouchDB wants to know _which revision you updated_, so it can stop you if there were any updates in the meantime. (Otherwise, you would wipe out those updates by overwriting them.) I'll get into update-conflict handling in a little bit; for now, just realize that TouchDB wants to see that `_rev` property in the properties you're putting.

Fortunately this is painlessly accomplished, since the `_rev` property was already in the dictionary you got from the `CouchDocument`. So all you need to do is _modify the properties dictionary_ and hand back the modified dictionary, which still contains the `_rev` property, to `putProperties:`

    NSMutableDictionary *contents = [[doc.properties mutableCopy] autorelease];
    BOOL wasChecked = [[contents valueForKey: @"check"] boolValue];
    [contents setObject: [NSNumber numberWithBool: !wasChecked] forKey: @"check"];

`docContent` is now a copy of the existing document (including the important `_rev` property), with the value of the `checked` property toggled.

Finally you save the document the same way you did when you created it:

    RESTOperation* op = [doc putProperties: contents];
    if (![op wait])
        [self showErrorAlert: @"Couldn't update the item" forOperation: op];

#### Update Conflicts

Now let's look at the messy reality of concurrent programming. The above example code is vulnerable to a race condition. If something else updates the document in between the calls to `document.properties` and `[document putProperties:]`, the operation will fail. (The error domain will be `CouchHTTPErrorDomain` and the error code 409, which is HTTP for "Conflict".)

"So what?" you might object. "My app is single-threaded, so it can't make any other changes in between." Ah, but most TouchDB apps use replication (since it's such an awesome feature), and replication runs in the background. So it's possible that one of your users might get unlucky and find that TouchDB sucked down a remote update to that very document, and inserted it a moment before he tried to save his own update. He'll get some weird error about a conflict. Then he'll try the operation again, and this time it'll work (because by now your CouchDocument has updated itself to the latest revision). This will annoy him and he'll go and lower his App Store rating of your app.

This is, admittedly, vanishingly unlikely to happen in the above example, because the elapsed time between getting and putting the properties is so short (microseconds, probably). It's more likely in a situation where it takes the user a while to make a change. For example, in a fancier to-do list app the user might open an inspector view, make multiple changes, then commit them. The app would probably fetch the document properties when the user presses the Edit button, let the user take as long as she wants to modify the UI controls, then save when she returns to the main UI. In this situation minutes may have gone by, and it's much more likely that in the meantime the replicator pulled down someone else's update to that same document.

I'll show you how to deal with this, but for simplicity I'll do it in the context of our rather trivial example. The easiest way to deal with this is to respond to a conflict by starting over and trying again. By now the `CouchDocument` will have updated itself to the latest revision, so you'll be making your changes to current content and won't get a conflict.

First we figure out what change we want to make -- in this case, the new setting of the checkbox:

    NSMutableDictionary *docContent = [[doc.properties mutableCopy] autorelease];
    BOOL wasChecked = [[docContent valueForKey:@"check"] boolValue];

Then we get the document contents, apply the change, and retry as long as there's a conflict:

    NSError* error = nil;
    do {
        docContent = [[doc.properties mutableCopy] autorelease];
        [docContent setObject:[NSNumber numberWithBool:!wasChecked] forKey:@"check"];
        [[doc putProperties: docContent] wait: &error];
    } while ([error.domain isEqualToString: CouchHTTPErrorDomain] && error.code == 409);

(Yes, there is a second call to `doc.properties`. But it's in the loop; the first call is redundant, but it's vital if there's a conflict and the loop has to execute a second time, so that `docContent` can pick up the new contents.)

### Deleting A Document

Deleting is a lot like updating; instead of calling `putProperties:` you call `DELETE`.

**Mini-FAQ about DELETE:**

 1. The name is in all caps because it's an HTTP verb.
 2. It's not declared as a method on `CouchDocument` because it's inherited from its base class [RESTResource][RESTRESOURCE_API].

Here's the sample code, which should be familiar looking by now:

    RESTOperation* op = [doc DELETE];
    if (![op wait])
        [self showErrorAlert: @"Couldn't delete the item" forOperation: op];

The same complications about conflicts apply. You won't get a conflict if someone else deleted the document first, but you will if someone modified it. Then you'll need to decide which takes precedence, and either redo the `DELETE` call or give up.


## 7. Views And Queries

The basic document API will get you pretty far, but real apps need to work with multiple documents. In a typical app, the top-level UI is probably going to show either all the documents or a relevant subset of them -- in other words, the results of a query.

As described above in the _Data Model_ section, querying a TouchDB (or CouchDB) database involves first creating a **view** which indexes the keys you're interested in, and then running a **query** to get the results of the view for the key or range of keys you're interested in. The view is persistent, like a SQL index.

Since there's no fixed schema for the view engine to refer to, and since the interesting bits of a document that we want it to index could be located anywhere in the document (including nested values inside of arrays and sub-objects), the view engine has to let us pick through each document to identify the relevant key (or keys) and values. That's what the view's **map function** is for: it's an app-defined function that's given a document's contents and returns (or 'emits') zero or more key/value pairs. It's those pairs that get indexed, ordered by key, and can then be queried efficiently, again by key.

### Example: An Address Book

For example, if you have an address book in a database, you probably want to query the cards by first or last name, for display or filtering purposes. To do that, you'd create two views: one would grab the first-name field and return it as the key, the other would return the last-name field as the key. (And what if you were originally just storing the full name as one string? Then your functions can detect that, split the full name at the space, and return the first or last name. That's how schema evolution works.)

You might also want to be able to look up people's names from phone numbers, so you can do Caller ID on incoming calls. For this you'd make a view whose keys are phone numbers. Now, a document might have multiple phone numbers in it, like so:

	{ "first": "Bob",
	  "last": "Dobbs"
	  "phone": {
	  		"home": "408-555-1212",
			"cell": "408-555-3774",
			"work": "650-555-8333"} }

No problem: the map function just needs to loop over the phone numbers and emit each one. You then have a view index that contains each phone number, even if several of them map to the same document.

### Getting All Documents

To start off with, for simplicity we'll look at a very useful predefined view called `_all_docs`. This is equivalent to a view with a map function that simply emits the `_id` field as the key: in other words, its index contains all docs, sorted by ID.

To query an existing view in CouchCocoa, we get a `CouchQuery` object for it. The built-in `_all_docs` view is accessed directly from the CouchDatabase:

	CouchQuery* query = database.allDocuments;

Before running the query, we can customize it. This is much like the SQL `SELECT` statement's `ORDER BY`, `OFFSET` and `LIMIT` clauses. Let's say we want the ten documents with the highest keys:

	query.limit = 10
	query.descending = YES;

(As a side effect we'll get the documents in reverse order, but that's easy to compensate for if it's not appropriate.)
Now we can iterate over the results:

	for (CouchQueryRow* row in query.rows) {
		NSLog(@"Doc ID = %@", row.key);
	}

`query.rows` returns an NSEnumerator that can be used with a `for...in` loop to iterate over the results. Each result is a `CouchQueryRow` object -- you might expect it to be a CouchDocument, but the key/value pairs emitted in views don't necessarily correspond one-to-one to documents, so a document might be present multiple times under different keys. If you want the document that emitted a row, you can get it from its `document` property.

### Creating A View

Now let's turn to views in general. The first part is creating the view by defining its map (and optionally reduce) function. In CouchDB these functions live as source code in special documents called "design documents"; TouchDB keeps the design documents for compatibility. Here's how the Grocery Sync example app sets up its by-date view:

    CouchDesignDocument* design = [database designDocumentWithName: @"grocery"];
    [design defineViewNamed: @"byDate" mapBlock: MAPBLOCK({
        id date = [doc objectForKey: @"created_at"];
        if (date) emit(date, doc);
    }) version: @"1.0"];

The names of the design document and view are arbitrary, but you'll need to use them later on when querying the view. The interesting part here is that `MAPBLOCK` expression, which is a block defining the map function. `MAPBLOCK` is just a preprocessor macro to simply the declaration of the block; here's what the block looks like without it:

	^(NSDictionary* doc, void (^emit)(id key, id value)) {
        id date = [doc objectForKey: @"created_at"];
        if (date) emit(date, doc);
    }

This is a block that takes two parameters:

 * An NSDictionary -- this is the contents of the document being indexed.
 * A function called `emit` that takes parameters `key` and `value`. This is the function your code calls to emit a key/value pair into the view's index.
 
Once you get that, the example map block is pretty straightforward: it looks for a `created_at` property in the document, and if it's present it emits it as the key, with the entire document contents as the value. (Emitting the document as the value is fairly common; it makes it slightly faster to read the document at query time, at the expense of some disk space.)

The view index will then consist of the dates of all documents, sorted in order. This is useful for displaying the documents ordered by date (which Grocery Sync does), or for finding all documents created within a certain range of dates.

Note that any document without a `created_at` field is ignored and won't appear in the view index. This means you can put other types of documents in the same database (maybe names and addresses of of grocery stores?) without them messing up the display of the shopping list.

IMPORTANT: The view index itself is persistent, but the `defineViewNamed:version:` method has to be called every time the app starts, before the view is accessed. This is because the map function _isn't_ persistent, it's an ephemeral block pointer, and it needs to be hooked up to TouchDB at runtime.

### Querying The View

Now that we've created the view, querying it is very much like querying `_all_docs`, except that we get the `CouchQuery` object from the design document not the database:

	CouchDesignDocument* design = [database designDocumentWithName: @"grocery"];
    CouchQuery* query = [design queryViewNamed: @"byDate"];

Every call to `queryViewNamed:` creates a new CouchQuery object, ready for you to customize by order, limit, etc. From here on out, you run the query exactly as described above under "Getting All Documents".

### Asynchronous Queries

For simplicity's sake, the above examples have run the query synchronously. But view queries are one thing you probably don't want to access synchronously, unless your data set is quite small. If the view index is out of date, because documents have been modified since it was last queried, the next query will need to update it. The index does get updated incrementally, but if there have been a lot of changes since the last time you queried the view, the delay can be noticeable. This might make your app's UI lock up for a noticeable time.

So what's the slow call? Turns out, it's the innocent looking `query.rows` property getter. A CouchQuery is a type of object called a _"future"_: it's an immediate reply to an asynchronous operation. Until the operation completes, the future is a placeholder, and rather than admit its fakery, if it's asked for something that it doesn't know yet, it blocks until the result is available.

To avoid blocking, you can run the query asynchronously by calling its `start` method and running your code as an `onCompletion` handler of the resulting operation:

	RESTOperation* op = [query start];
	[op onCompletion: ^{
        if (op.error) {}
            [self showErrorAlert: @"Couldn't fetch rows" forOperation: op];
		} else {
			for (CouchQueryRow* row in query.rows) {
				NSLog(@"Doc ID = %@", row.key);
			}
		}
	}];

This way, the call to `query.rows` is deferred until the query has finished. At that point the results are available, so the `rows` accessor can return them immediately without waiting.

### Updating Queries

It can be useful to know whether the results of a query have changed. You might have generated some complex output, like a fancy graph, from the query rows, and would prefer to save the work of recomputing the graph if nothing's changed. You can accomplish this by keeping the CouchQuery object around, and then later checking its `rowsIfChanged` property. This property returns `nil` if the results are the same as last time, or a new row enumerator if they're different:

	CouchQueryEnumerator* newRows = query.rowsIfChanged;
	if (newRows != nil) {
		for (CouchQueryRow* row in newRows) {
			// ... do something complex with the rows
		}
	}

### Live Queries

Even better than _checking_ for a query update is to be _notified_ when one happens. Users expect apps to be "live" and don't want to have to press a Refresh button to see new data. This is especially true if data might arrive over the network at any time through synchronization: that new data needs to show up right away.

For this reason CouchCocoa has a very useful subclass of CouchQuery called `CouchLiveQuery`. It acts the same, except that the value of its `rows` property updates automatically as the database changes, and better yet, the `rows` property is _observable_ using Cocoa's Key-Value Observing (KVO) mechanism. That means you can register for immediate notifications when it changes, and use those to drive user-interface updates.

To create a CouchLiveQuery you just ask a regular query object for a live copy of itself. You can then register as an observer:

	self.liveQuery = query.asLiveQuery;
    [self.liveQuery addObserver: self forKeyPath: @"rows" options: 0 context: NULL];

(Don't forget to remove the observer when cleaning up!) The observation method might look like:

	- (void) observeValueForKeyPath: (NSString*)keyPath ofObject: (id)object
	                         change: (NSDictionary*)change context: (void*)context 
	{
	    if (object == self.liveQuery) {
			for (CouchQueryRow* row in [object rows]) {
				// update the UI
			}
		}
	}

### The Automatic Table Source

And what's even better than a live query? A live query that automatically acts as the data source of a `UITableView`. That's what CouchUITableSource provides: it's an implementation of `UITableViewDataSource` that observes a `CouchLiveQuery` and syncs the table with the view rows. To use it, you need to:

 1. Instantiate one (duh) -- one easy way is to put one in the same xib as the table view
 2. Set its `tableView` property to the `UITableView` (this is an IBOutlet so you can wire it up)
 3. Set its `query` property to a `CouchLiveQuery`
 4. Set its `labelProperty` property to the name of a property in the view row's value (or in the associated document): the value of this property is the text that will be displayed in the table cell's label.

If you want more control over the label, or want to use a fancier cell with more than just text, you can implement the `CouchUITableDelegate` protocol and set that object as the table source's delegate. This gives you a number of optional methods you can implement that will allow you to substitute your own UITableCell, handle errors, etc. See the class documentation for details.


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
[COUCHCOCOA_API]: http://labs.couchbase.com/CouchCocoa/docs/
[COUCHDOCUMENT]: http://labs.couchbase.com/CouchCocoa/docs/interfaceCouchDocument.html
[RESTRESOURCE_API]: http://labs.couchbase.com/CouchCocoa/docs/interfaceRESTResource.html
[GETTINGSTARTED]: http://shop.oreilly.com/product/0636920020837.do
