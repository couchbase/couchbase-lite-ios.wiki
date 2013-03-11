In some use cases you may want to install a database along with your app, instead of pulling it from a server on the first launch.

Pros:
* Generally faster to download as a zipped-up part of the app, rather than through the CouchDB replication protocol.
* Shifts bandwidth from your servers to Apple's :)
* May improve the first-launch user experience to not have a lengthy "Downloading additional data..." screen.

Cons:
* Changing the initial contents requires resubmitting the app to Apple.
* Increases the app's disk usage since the database is copied, and the initial version remains inside the app bundle.

## How To Do It

1. Set up the database
2. Build the database into your app bundle as a resource
3. At launch time, check whether the database exists in Couchbase Lite
4. If not, tell `CBLDatabase` to install your database from the app bundle

### Set Up The Database

This is largely self-explanatory, but keep in mind that Couchbase Lite keeps a history of every document, and those take up space. 

If you're creating the database locally, then to make it as small as possible you should ideally populate it by PUTting every document once, rather than updating documents multiple times. (If you've done this, you'll be able to tell because every document's revision ID will start with `1-`.)

If instead you're starting with a snapshot of a live database from a server, then create a new local database and replicate the source database into it. If you didn't start the replication with an empty local database, call `-compact` on it afterwards to get rid of any older revision/attachment data.

(By the way, when I say "create the database" I mean with Couchbase Lite, not CouchDB. The two have entirely different file formats, and Couchbase Lite can't read CouchDB database files. The Couchbase Lite Xcode project has a target called TouchServ that builds a small Mac app that does nothing but run the REST API; this is a useful tool for creating databases and running replications locally on your development machine.)

### Extract & Build The Database

The local database will by default be in the `Application Support` directory tree of the app you used to create it. The main database file has a `.touchdb` extension. If your database has attachments, you'll also need the "_databasename_ attachments" directory that's adjacent to it.

Add these to your Xcode project. If you're adding the attachments folder, make sure that in the Add Files sheet you select the "Create folder references for any added folders" radio button, so that the folder structure will be preserved; otherwise the individual attachment files will all be added as top-level bundle resources.

### Install The Database

When your app launches, after creating a `CouchDatabase` instance for its database, it should check whether the database exists. If not, it should copy it from the app bundle. The code looks like this:

    
    CBLManager* dbManager = [[CBLManager sharedInstance] init];
    CBLDatabase* database = [dbManager databaseNamed: @"Catalog" 
                                               error: &error];
    if (!database) {
        NSString* cannedDbPath = [[NSBundle mainBundle] pathForResource: @"Catalog"
                                                                 ofType: @"touchdb"];
        NSString* cannedAttPath = [[NSBundle mainBundle] pathForResource: @"Catalog attachments"
                                                                  ofType: @""];
        BOOL ok = [dbManager replaceDatabaseNamed: @"Catalog" 
                                 withDatabaseFile: cannedDbPath
                                  withAttachments: cannedAttPath
                                            error: &error];
        NSAssert(ok, @"Failed to install database: %@", error);
        CBLDatabase* database = [dbManager databaseNamed: @"Catalog"
                                                   error: &error];
        NSAssert(database, @"Failed to open database");
    }
    
