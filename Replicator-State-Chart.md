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

## Sample Flows
### Basic 
Stopped -> Starting -> Running -> Stopping -> Stopped
### Start -> Offline 
Stopped -> Starting -> Offline
### Online <-> Offline
Stopped -> Starting -> Running -> Offline -> Starting -> Running
### Offline -> Stop       
 Stopped -> Starting -> Running -> Offline -> Stopping -> Stopped
### Suspend -> Unsuspend
 Stopped -> Starting -> Running -> Suspending -> Suspended -> Starting -> Running
### Suspend -> Stop
 Stopped -> Starting -> Running -> Suspending -> Suspended -> Stopping -> Stopped
### Suspending -> Stop
 Stopped -> Starting -> Running -> Suspending -> Stopping -> Stopped
