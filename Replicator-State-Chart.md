Vertical to Horizontal transition of the internal replicator's state.

States          |Stopped|Stopping|Suspended|Suspending|Offline|Running|Starting
----------------|:-----:|:------:|:-------:|:--------:|:-----:|:-----:|:------:
Stopped         |       |        |         |          |       |       |:x:
Stopping        |:x:    |        |         |          |       |       |
Suspended       |       |:x:     |         |          |       |       |:x:
Suspending      |       |:x:     |:x:      |          |       |       |
Offline         |       |:x:     |         |:x:       |       |       |:x:
Running         |       |:x:     |         |:x:       |:x:    |       |
Starting        |       |:x:     |         |:x:       |:x:    |:x:    |

