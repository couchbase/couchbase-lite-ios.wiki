To sync successfully with a remote database that requires authentication, your app will need to register credentials ahead of time. They will then get used automatically when there’s a connection to that server. Here’s an example of how to do this for Cloudant:

    NSURLCredential* cred;
    cred = [NSURLCredential credentialWithUser: @"snej"
                                      password: @"XXXX"
                                   persistence: NSURLCredentialPersistencePermanent];
    NSURLProtectionSpace* space;
    space = [[[NSURLProtectionSpace alloc] initWithHost: @"snej.cloudant.com"
                                                   port: 443
                                               protocol: @"https"
                                                  realm: @"Cloudant Private Database"
                                   authenticationMethod: NSURLAuthenticationMethodDefault]
             autorelease];
    [[NSURLCredentialStorage sharedCredentialStorage] setDefaultCredential: cred
                                                        forProtectionSpace: space];

This is best done right after the user has entered her name/password in your config UI. Since this specifies permanent persistence, the credential store will write the password securely to the Keychain. From then on, NSURLConnection (Cocoa's underlying HTTP client engine) will find it when it needs to authenticate with that same server.

(If you don’t want the password stored, use NSURLCredentialPersistenceForSession. But then you’ll need to call the above code on every launch, begging the question of where you get the password from; the alternatives are generally less secure than the Keychain.)

In my experiments I found that the OS is pretty picky about the parameters of the protection space. If they don’t match exactly — including the port and the realm string — the credentials won’t be used and the sync will fail with a 401 error.

## What's My Realm?

If you need to figure out the actual realm string for the server, you can use ‘curl’ or an equivalent tool to examine the "WWW-Authenticate" response header for an auth failure:

    $ curl -i -X POST http://snej.cloudant.com/dbname/
    HTTP/1.1 401 Unauthorized
    WWW-Authenticate: Basic realm="Cloudant Private Database"

    $ curl -i -X PUT https://domain.iriscouch.com/dbname
    HTTP/1.1 401 Unauthorized
    WWW-Authenticate: Basic realm="administrator"

If you try this and the server isn't returning a WWW-Authenticate header, you'll need to change the CouchDB configuration to enable it. This includes specifying the value of that header, which means you get to make up any realm value you want. In the CouchDB configuration (text file or Futon web UI) add a key named `WWW-Authenticate` to the `[httpd]` section. Give it the value `Basic realm="administrator"`, where you can optionally change `administrator` to any other realm value you want.

## Hardcoding

As an alternative to the above, you can hardcode the username and password into the URL of the remote database, using the standard syntax. In the same situation as the above example, the URL to specify would be

    https://snej:XXXX@snej.cloudant.com/databasename

This is less secure because the password is stored in plaintext form.

## Please Adjust Your Server

You may find that the server keeps failing you with a 401 even though you're sure you've set the right credentials. If so, your CouchDB instance may need its configuration tweaked. By default, CouchDB isn't exactly in accordance with the HTTP spec and doesn't support HTTP authentication. 

> (How not? When it returns the 401 Unauthorized status, it’s supposed to also send a “WWW-Authenticate:” header describing what form of auth the client can use to try again. But it doesn’t. Without that header, the client (NSURLConnection in this case) treats the 401 as fatal and gives up without looking for credentials. According to CouchDB developers, this was deliberately done so that Futon and CouchApps don’t cause a browser HTTP auth panel to pop up, because “the popup dialog cannot be controlled or styled, and the browser's rendering is considered unacceptable.”)

The workaround is to uncomment the following line in the server's ‘default.ini’ configuration file, or to make the corresponding change in the "httpd” section via Futon’s config UI:

    ; Uncomment next line to trigger basic-auth popup on unauthorized requests.
    ;WWW-Authenticate = Basic realm="administrator"

## OAuth

CouchDB supports OAuth 1 (but _not_ yet the newer OAuth 2) for client authentication, so if this has been configured in your upstream database, you can replicate with it by providing OAuth tokens. These go into the JSON replication description in [the same format used by CouchDB's replicator](http://wiki.apache.org/couchdb/Replication?highlight=%28OAuth%29#Authentication). The `source` or `target` property that specifies the remote database becomes a JSON object instead of a string, with an `auth` sub-property that contains the credentials. Continuing the previous examples:

    {"source": "localdb",
     "target": {
        "url": "https://snej.cloudant.com/databasename",
        "auth": {
            "oauth": {
                "consumer_secret": "...", "consumer_key": "...", "token_secret": "...", "token": "..."
            }
        }
    }

## Important Future Directions

In the future there will be a delegate API that lets Couchbase Lite call back to your app when it needs credentials, so you can pop up a login window or something similar.