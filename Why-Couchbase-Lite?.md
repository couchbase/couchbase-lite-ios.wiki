## First, What Is It?

**Couchbase Lite** is a lightweight, document-oriented (NoSQL), syncable database engine suitable for embedding into mobile or desktop apps.

Think of it this way: If [Apache CouchDB](http://couchdb.apache.org) is MySQL, and [Couchbase Server](http://www.couchbase.com/couchbase-server/overview) is Oracle, then Couchbase Lite is SQLite.

**Lightweight** means:

* Embedded: The database engine is a library linked into the app, not a separate server process.
* Small code size: currently under 400kbytes. This is important to mobile apps, which are often downloaded over cell networks.
* Quick startup time on relatively-slow CPUs: currently under 50ms on recent iPhones.
* Low memory usage with typical mobile data-sets. The expectation is the number of documents will not be huge, although there may be sizable multimedia attachments.
* "Good enough" performance with these CPUs and data-sets. (Exact figures depend on your data and application, of course.)

**Document-oriented** means:

* Like other modern databases (Couchbase, CouchDB, MongoDB...) it stores records in flexible [JSON](http://json.org) format instead of requiring predefined schemas or normalization.
* Records/documents can have arbitrary-sized binary attachments, like multimedia content.
* Your application's data format can evolve over time without any need for explicit migrations.
* Map/reduce indexing allows fast lookups without needing to use special query languages.

**Syncable** means:

* Any two copies of a database can be brought into sync via an efficient, reliable, proven REST-based [[protocol|Replication-Algorithm]] pioneered by Apache CouchDB.
* Interoperates with CouchDB, BigCouch and PouchDB, and with hosted services like [Cloudant](http://cloudant.com) and [IrisCouch](http://iriscouch.com).
* Sync can be on-demand or continuous (with a latency of a few seconds).
* The sync engine supports intermittent and unreliable network connections.
* Conflicts can be detected and resolved, with app logic in full control of merging.
* Revision trees allow for complex replication topologies, including server-to-server (for multiple data centers) and peer-to-peer, without data loss or false conflicts.

Couchbase Lite is in development for iOS, Android and Mac OS X. It's open source, released under an Apache 2.0 license.

The native APIs are Objective-C (iOS, Mac) and Java (Android), but an optional internal REST API adapter allows it to be called from other languages like JavaScript and C#, for use in apps built with PhoneGap, Titanium or MonoTouch.

## History

2009: **Apache CouchDB** pioneered adding sync capabilities and map/reduce indexing to a general-purpose database. It's been quite successful as both a data and application server.

2011: **Couchbase, Inc.** began merging CouchDB into **Membase**, an insanely fast scaleable NoSQL database, to produce a high-end document database server.

2011: Couchbase ported CouchDB to mobile platforms. The resulting product, **Couchbase Mobile**, worked but was deemed too large and slow-launching due to its reliance on interpreted languages (Erlang and JavaScript.)

2012: As an R&D project, Couchbase Labs developed a new database called **TouchDB**. It used SQLite -- already built into the OS -- as its underlying data store, and added a CouchDB-compatible document model and replication protocol written in native code. This proved very successful, and TouchDB was enthusiastically adopted by developers and used in [[several commercial apps|Couchbase-Lite-In-The-Wild]].

2012: Couchbase shipped its flagship **Couchbase Server 2** database. It kept the high performance of Membase, and added CouchDB's map/reduce query engine; but CouchDB's replication-enabling features like revision histories were stripped out to preserve performance.

2013: Couchbase is turning TouchDB into a product, under the official name **Couchbase Lite**. It's being made even smaller and faster. And from the other direction, we're building a server-side gateway component to Couchbase Server to re-enable replication capabilities.

## Why Use Couchbase Lite?

In a word: **Sync**. Data syncing is incredibly useful for mobile apps, for many reasons:

* It lets users work with their data on multiple devices, from phones to desktop computers.
* It lets groups of users collaborate on shared data.
* It lets companies update data sets (whether corporate databases or restaurant directories) in one central place and have the updates delivered efficiently to clients.
* It makes apps more responsive, and even lets them work offline, by _taking network I/O out of the critical path_. The app's UI operates on local data, and syncing runs in the background.

However, syncing is very difficult to implement properly. It requires special metadata (like vector clocks or revision trees), has to handle network partition and data conflicts, and its algorithms have to work incrementally and be highly failure-tolerant. Some mobile developers have waded into ad-hoc sync implementations and found themselves over their heads, with delayed or canceled products. It's better to use a solution that already works.
