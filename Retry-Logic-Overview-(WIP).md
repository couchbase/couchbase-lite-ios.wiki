This document exists to be the authoritative document on retrying requests over a network.  There are quite a few places where this applies during the replication process.  This will cover what should happen in the event of both a transient and permanent error.  A transient error is one that is expected to pass given a relatively short period of time (such as a connection timeout, or a 503).  A permanent error is the opposite (such as a 401 or 404), and is not likely to recover without intervention.  This document will not cover other replication logic such as "going offline."

The flow of the replication retry follows:

1. Replication attempts to run
2. The database endpoint is unreachable, go to 6
3. A connection error occurs
    * 3a The connection error is transient, go to 4
    * 3b The connection error is permanent, go to 5
4. Retry according to the applied retry strategy (not customizable on all platforms)
    * 4a The retry strategy fails, go to 5
    * 4b The retry strategy succeeds, go to 1
5. At this point the error is considered a permanent one
    * 5a The replication is continuous.  Switch to idle, set last error, enter long delay (~60 sec) and go to 1
    * 5b The replication is non-continuous.  Set last error, give up and stop the replication
6. The initial request is not reachable
    * 6a The device has no network connection.  Switch to offline, set last error, and wait for network connection change.
    * 6b The device has a network connection.  Switch to offline, set last error, enter long delay (~60 sec) and go to 1

Examples:
Start non-continuous replication<br>
Initial connection reports 401 (Unauthorized)<br>
Stop replication, callback for error and stopped status (two notifications)

Start non-continuous replication<br>
Halfway through, a 503 error is encountered (Service Unavailable)<br>
Error is transient, so retry<br>
Retry succeeds, replication continues

Start non-continuous replication<br>
Halfway through, a connection time out happens<br>
Error is transient, so retry<br>
Retry failed, replication stops

Start a continuous replication<br>
A 404 error is encountered on the endpoint<br>
Permanent error, so don't retry the request<br>
Enter master retry loop (wait 60 sec and restart replication)