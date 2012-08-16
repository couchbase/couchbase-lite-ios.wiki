**[[TABLE OF CONTENTS|Guide:-Introduction]]**

# 8. Replication

Here we are: this is the feature that probably induced you to want to use TouchDB. You have progressed well through the info-dump, Grasshopper, and are ready to learn the secret techniques of document syncing.

Replication is conceptually simple — "Take everything that's changed in database A and copy it over to database B", but it comes with a sometimes-confusing variety of options:

* **Push vs Pull.** This is really just a matter of whether A or B is the remote database.
* **Continuous vs. one-shot.** A one-shot replication proceeds until all the current changes have been copied, then finishes. A continuous replication keeps the connection open, idling in the background and watching for more changes; as soon as any happen, it copies them. (TouchDB's replicator is aware of connectivity changes, so if the device goes offline the replicator will watch for the server to become reachable again, and then reconnect.)
* **Persistent vs. non-persistent.** Non-persistent replications, even continuous ones, are forgotten after the app quits. Persistent replications are remembered in a special `_replicator` database. This is most useful for continuous replications: by making them persistent, you ensure they will always be ready and watching for changes, every time your app launches.
* **Filters.** Sometimes you only want particular documents to be replicated, or you want particular documents to be ignored. To do this you can define a filter function. The function simply takes a document's contents and returns `true` if it should be replicated.

## Creating A Replication

Replications are represented in CouchCocoa by objects, of class `CouchReplication` (for non-persistent ones) or `CouchPersistentReplication`. We'll focus on the persistent kind first, as they're more commonly used. You get them by asking the local `CouchDatabase`, calling `replicationFromDatabaseAtURL:` or `replicationToDatabaseAtURL:`. Or you can get a bulk discount by calling `replicateWithURL:` to set up a bidirectional replication:

    NSArray* repls = [self.database replicateWithURL: newRemoteURL exclusively: YES];
    self.pull = [repls objectAtIndex: 0];
    self.push = [repls objectAtIndex: 1];

The `exclusively: YES` option will seek out and remove any pre-existing replications with other remote URLs. This is useful if you only sync with one server at a time and just want to change the address of that server.

It's not strictly necessary to keep references to the replication objects, but you'll need them if you want to monitor their progress.

## Monitoring Replication Progress

A replication object has several properties you can observe to track its progress. The most useful are:

 * **.completed** — the number of documents copied so far in the current batch
 * **.total** — the total number of documents to be copied
 * **.error** — will be set to an `NSError` if the replication fails
 * **.mode** — an enumeration that tells you whether the replication is stopped, offline, idle or active. (Offline means the server is unreachable over the network. Idle means the replication is continuous but there is currently nothing left to be copied.)

Generally you can get away with just observing `.completed`:

    [self.pull addObserver: self forKeyPath: @"completed" options: 0 context: NULL];
    [self.push addObserver: self forKeyPath: @"completed" options: 0 context: NULL];

Your observation method might look like this:

	- (void) observeValueForKeyPath:(NSString *)keyPath ofObject:(id)object 
	                         change:(NSDictionary *)change context:(void *)context
	{
	    if (object == pull || object == push) {
	        unsigned completed = pull.completed + push.completed;
	        unsigned total = pull.total + push.total;
	        if (total > 0 && completed < total) {
	            [self showProgressView];
	            [progressView setProgress: (completed / (float)total)];
	        } else {
	            [self hideProgressView];
	        }
	    }
	}

Here `progressView` is a `UIProgressView` that shows a bar-graph of the current progress. The progress view is only shown while replication is active, i.e. when `total` is nonzero.

Don't expect the progress indicator to be completely accurate! It may jump around because the `.total` property changes as the replicator figures out how many documents need to be copied. And it may not advance smoothly, because some documents may take much longer to transfer than others if they have large attachments. But in practice it seems accurate enough to give the user an idea of what's going on.

## One-Shot Replications

In some case you don't want a persistent replication; maybe you just want to pull (or push) once. Or maybe you want to control exactly when replication happens instead of letting TouchDB schedule it. In that case you can create non-persistent replications:

	CouchReplication* pull = [self.database pullFromDatabaseAtURL: remoteURL];

or

	CouchReplication* push = [self.database pushToDatabaseAtURL: remoteURL];

Note that these create a different class of object, `CouchReplication` as opposed to `CouchPersistentReplication`. By historical accident these classes are unrelated (one isn't a superclass of the other), but they have almost the same API.

## Document Validation

Pulling from another database may require some trust in that database -- you're importing documents (and changes to documents) that were created elsewhere. Aside from issues of security and authentication, how can you be sure the documents are even formatted correctly? Your application logic probably makes assumptions about what properties and values documents have, and if you pulled down a document with invalid properties it could confuse your code.

The solution to this is to add a validation function to your database. This function is called on every document being added or updated; it gets to decide whether the document should be accepted, and can even decide which HTTP error code to return, most commonly 403 Forbidden, but possibly 401 Unauthorized.

**NOTE:** Validation functions aren't just called during replication: they see _every_ insertion or update, so they can also be used to sanity-check your own application code. If you forget this, you may occasionally be surprised by getting a 403 Forbidden error from a document update, if you attempted a change that's rejected by one of your own validation functions!

For reasons of compatibility with CouchDB, validation functions are attached to design documents. Each design document can have one. Here's an example definition from the Grocery Sync sample code. This is a real-life example of self-protection from bad data -- during development there was a time when the Android Grocery Sync app was generating dates in the wrong format, which confused the iOS app when it pulled down the documents created on Android. We fixed the bug but the affected docs were still in server-side databases. So I added a validation function to reject the docs that had incorrect dates:

    CouchDesignDocument* design = [database designDocumentWithName: @"grocery"];
    design.validationBlock = VALIDATIONBLOCK({
        if (newRevision.deleted)
            return YES;
        id date = [newRevision.properties objectForKey: @"created_at"];
        if (date && ! [RESTBody dateWithJSONObject: date]) {
            context.errorMessage = [@"invalid date " stringByAppendingString: date];
            return NO;
        }
        return YES;
    });

This validation block ensures that the document's `created_at` property, if present, is in valid ISO-8601 date format.

The validation block takes two parameters: `newRevision` is the new document revision to be approved, and `context` is an object you can use to communicate with the database. The block should look at `newRevision.properties` and determine whether they're valid; if so it returns `YES`, else `NO`. If the revision is invalid it can set `context.errorMessage` or `context.errorType` to customize the error returned.

Note that the example design block first checks whether the revision is deleted and if so returns `YES`. This is a common idiom: a "tombstone" revision marking a deletion usually has no properties at all, so it doesn't make sense to check their values. Another reason to check for deletion is to enforce rules about which documents are allowed to be deleted: for example, you could disallow deletion of a document whose `status` property was not first set to `completed`.

But how could you make that check, since it requires looking at the _current_ value of the `completed` property, before the deletion? You can get the currently active revision from the context's `currentRevision` property. This is very useful for enforcing immutable properties, or other restrictions on what changes can be made to a property. (The context also has some convenience methods like `changedKeys` and `disallowChangesTo:` that can be useful for this.)

(`newRevision` and `context` are of classes `TDRevision` and `TDValidationContext`, respectively. This is a rare case where you interact directly with TouchDB classes instead of going through CouchCocoa. You can find the full definitions of these classes in the TouchDB headers `TDRevision.h` and `TDDatabase+Insertion.h`.)

## Filtered Replications

It's pretty common to want to replicate only a subset of documents, especially when pulling from a huge cloud database down to a limited mobile device. For this purpose, TouchDB (like CouchDB) supports user-defined filter functions in replications. A filter function is registered with a name; it takes a document's contents as a parameter and simply returns true or false to indicate whether it should be replicated.

### Filtered Pull

Filter functions are run on the _source_ database. In a pull, that would be the remote CouchDB server, so that server must have the appropriate filter function. CouchDB filters are written in JavaScript (usually) and stored in design documents. The [API documentation][FILTER_API] on the CouchDB wiki has details. This does mean that if you don't have admin access to the server, you are restricted to the set of already existing filter functions.

To use an existing remote filter function in a pull replication, set the replication's `filter` property to the filter's full name, which which is the design document name, a slash, and then the filter name:

	pull.filter = @"grocery/sharedItems";

### Filtered Push

During a push, on the other hand, the filter function runs locally in TouchDB. As with map/reduce functions, the filter function is nominally associated with a design document, but has to be specified at runtime as a native block pointer. Here's an example of defining a filter function that passes only documents with a `"shared"` property with a value of `true`:

    CouchDesignDocument* design = [database designDocumentWithName: @"grocery"];
	[design defineFilterNamed: @"sharedItems"
	                    block: ^(NSDictionary* doc) {
							return [[doc objectForKey: @"shared"] booleanValue];
					    }];

This function can then be plugged into a push replication using its full name:

	push.filter = @"grocery/sharedItems";

### Parameterized Filters

Filter functions can be made more general-purpose by taking parameters. For example, a filter could pass documents whose `"owner"` property has a particular value, allowing the user name to be specified by the replication. That way there doesn't have to be a separate filter for every user.

To specify parameters in CouchCocoa, set the `filterParams` property of the replication object. Its value is a dictionary that maps parameter names to values. The dictionary must be JSON-compatible, so the values can be any type allowed by JSON.

CouchDB-based filter functions access the parameters through the HTTP request object (the `query` property of the `req` argument to the function).

## Authentication

It's likely that the remote database TouchDB replicates with will require authentication; particularly for a push, since the server is unlikely to accept anonymous writes! In this case the replicator will need to log into the remote server on your behalf.

**SECURITY TIP:** CouchDB only supports HTTP "Basic" auth, not the more secure Digest auth. Since Basic auth sends the password in easily-readable form, it is _only_ safe to use it over an HTTPS (SSL) connection, or over an isolated network you're confident has full security. So before configuring authentication, please make sure the remote database URL has the `https:` scheme.

You'll need to register login credentials for the replicator to use. There are several ways to do this, and most of them use the standard credential mechanism provided by the Foundation framework.

### Hardcoded Username/Password

The simplest but least-secure way to store credentials is to use the standard syntax for embedding them in the URL of the remote database, for example

	https://frank:s33kr1t@example.cloudant.com/database/

This URL specifies a username `frank` and password `s33kr1t`. If you use this as the remote URL when creating a replication, TouchDB will know to use the included credentials. The drawback of course is that the password is easily readable by anything with access to your app's files. (This is less of a big deal on a sandboxed platform like iOS than it is on Android or Mac OS.)

### Using The Credential Store

The better way to store credentials is in the `NSURLCredentialStore`, which is a Cocoa system API that can store credentials either in memory or in the secure (encrypted) Keychain. They will then get used automatically when there’s a connection to the matching server.

Here’s an example of how to register a credential for a database on Cloudant.com. First create a [credential object][NSURLCREDENTIAL] containing the username and password, as well as an indication of the persistence with which they should be stored:

    NSURLCredential* cred;
    cred = [NSURLCredential credentialWithUser: @"frank"
                                      password: @"s33kr1t"
                                   persistence: NSURLCredentialPersistencePermanent];

Then create a "[protection space][NSURLPROTECTIONSPACE]", which defines the URLs that the credential applies to:

    NSURLProtectionSpace* space;
    space = [[[NSURLProtectionSpace alloc] initWithHost: @"example.cloudant.com"
                                                   port: 443
                                               protocol: @"https"
                                                  realm: @"Cloudant Private Database"
                                   authenticationMethod: NSURLAuthenticationMethodDefault]
             autorelease];

Finally, register the credential for the protection space:

    [[NSURLCredentialStorage sharedCredentialStorage] setDefaultCredential: cred
                                                        forProtectionSpace: space];

This is best done right after the user has entered her name/password in your config UI. Since this example specified _permanent_ persistence, the credential store will write the password securely to the Keychain. From then on, NSURLConnection (Cocoa's underlying HTTP client engine) will find it when it needs to authenticate with that same server.

The Keychain is a secure place to store secrets: it's encrypted with a key derived from the user's iOS passcode, and managed only by a single trusted OS process. But if you don’t want the password stored to disk, use `NSURLCredentialPersistenceForSession` instead. But then you’ll need to call the above code on every launch, begging the question of where you get the password from; the alternatives are generally less secure than the Keychain.

**NOTE:** The OS is pretty picky about the parameters of the protection space. If they don’t match exactly — including the `port` and the `realm` string — the credentials won’t be used and the sync will fail with a 401 error. This is annoying to troubleshoot. In case of mysterious auth failures, double-check the all the credential's and protection space's spelling and port numbers!

#### What's My Realm?

If you need to figure out the actual realm string for the server, you can use `curl` or an equivalent HTTP client tool to examine the "WWW-Authenticate" response header for an auth failure:

    $ curl -i -X POST http://example.cloudant.com/dbname/
    HTTP/1.1 401 Unauthorized
    WWW-Authenticate: Basic realm="Cloudant Private Database"

    $ curl -i -X PUT https://example.iriscouch.com/dbname
    HTTP/1.1 401 Unauthorized
    WWW-Authenticate: Basic realm="administrator"

### OAuth

[OAuth](http://oauth.net) is a complex and confusing protocol that, among other things, allows a user to use an identity from one site (such as Google or Facebook) to authenticate to another site (such as a CouchDB server) _without_ having to trust the relying site with the user's password.

CouchDB supports OAuth version 1 (but _not_ yet the newer OAuth 2) for client authentication, so if this has been configured in your upstream database, you can replicate with it by providing OAuth tokens:

	replication.OAuth = @{ @"consumer_secret": consumerSecret,
		 				   @"consumer_key": consumerKey,
						   @"token_secret": tokenSecret,
						   @"token": token };

Getting these four values is somewhat tricky, involving authenticating with the origin server (the site at which the user has an account/identity.) Usually you'll use an OAuth client library to do the hard work, such as [Google's](http://code.google.com/p/gtm-oauth/) or [Facebook's](https://github.com/facebook/facebook-ios-sdk).

OAuth tokens expire after some time, so if you install them into a persistent replication, you'll still need to call the client library periodically to validate them, and if they're updated you'll need to update them in the replication settings.


## Replication Conflicts

Replication is a bit like merging branches in a version control system (or pushing and pulling in Git.) And just as in version control, you can run into conflicts if incompatible changes have been made to the same data. In TouchDB this happens if a replicated document is changed differently in the two databases, and then one database is replicated to the other. Now both of the changes exist there. Here's an example scenario:

 1. Create mydatabase on device A.
 2. Create document 'doc' in mydatabase. Let's say its revision ID is '1-foo'.
 3. Push mydatabase from device A to device B. Now both devices have identical copies of the database.
 4. On device A, update 'doc', producing new revision '2-bar'.
 5. On device B, update 'doc' differently, producing new revision '2-baz'. (No, this does not cause an error. The different revision 2 is in a different copy of the database on device A, and device B has no way of knowing about it yet.)
 6. Now push mydatabase from device A to device B again. (Transferring in the other direction would lead to similar results.)
 7. On device B, mydatabase now has _two_ current revisions of 'doc': both '2-bar' and '2-baz'.
 
(You might ask why the replicator allows the two conflicting revisions to coexist, when a regular PUT doesn't. The reason is that if the replicator were to give up and fail with a 409 Conflict error, the app would be in a bad state. It wouldn't be able to resolve the conflict because it doesn't have easy access to both revisions, since the other one is on the other device. By accepting conflicting revisions, the replicator allows apps to resolve the conflicts by operating only on local data.)
 
What happens on device B now when the app tries to get the contents of 'doc'? For simplicity, TouchDB preserves the illusion that one document ID maps to one current revision. It does this by choosing one of the conflicting revisions, '2-baz' as the "winner" which will be returned by default from API calls. So if the app on device B doesn't look too close, it will think that only this revision exists, and the one from device A will be ignored.

### Detecting & Resolving Conflicts

There are two ways to detect a conflict:

* Add the URL query `?conflicts=true` when getting the document contents; if the document is in conflict this will add a `_conflicts` property to the result, listing the conflicting revision IDs;
* or create a view that finds all conflicts, by having its map function look for a `_conflicts` property and emit a row if it's present.

In either case, once a conflict is detected, you resolve it by deleting the revisions you don't want, and optionally putting a revision containing the merged contents. So in the example, if the app wants to keep one revision it can just delete the other one. But more likely it'll need to merge parts of each revision, so it can do so, delete revision '2-bar' and put the new merged copy as a child of '2-baz'.
 

## Further Reading

### Replication REST API:

* The "[Replication][REPLICATION_GUIDE]" chapter of _CouchDB: The Definitive Guide_
* The [Replication API reference][REPLICATION_REF] in the CouchDB wiki
* The description of TouchDB's [replication algorithm](Replication-Algorithm)

### Validation:

* The "[Validation Functions](http://guide.couchdb.org/draft/validation.html)" chapter of the _Definitive Guide_

### Authentication:

* The "[Security Features Overview](http://guide.couchdb.org/draft/security.html)" in the CouchDB wiki describes how user accounts and authentication are configured in CouchDB.
* General overview of [HTTP Basic authentication](http://en.wikipedia.org/wiki/Basic_access_authentication)

### Conflicts & Data Design:

* How to [design your data model for replication](http://wiki.apache.org/couchdb/How_to_design_for_replication)
* The "[Conflict Management](http://guide.couchdb.org/draft/conflicts.html)" chapter of the _Definitive Guide_
* How to [handle conflicts during replication](http://wiki.apache.org/couchdb/Replication_and_conflicts)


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
[FILTER_API]: http://wiki.apache.org/couchdb/Replication#Filtered_Replication
[REPLICATION_REF]: http://wiki.apache.org/couchdb/Replication
[REPLICATION_GUIDE]: http://guide.couchdb.org/draft/replication.html
[NSURLPROTECTIONSPACE]: https://developer.apple.com/library/ios/#documentation/Cocoa/Reference/Foundation/Classes/NSURLProtectionSpace_Class/Reference/Reference.html
[NSURLCREDENTIAL]: https://developer.apple.com/library/ios/#documentation/Cocoa/Reference/Foundation/Classes/NSURLCredential_Class/Reference/Reference.html