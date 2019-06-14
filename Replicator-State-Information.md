# State Chart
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

------
# Replicator State Changes

## Transient/Network Error 
<img width="651" alt="NetworkError" src="https://user-images.githubusercontent.com/10448770/59533342-0ae1ea00-8ea0-11e9-94ae-96d3f7d9b591.png">

## App Background
<img width="728" alt="AppBackground" src="https://user-images.githubusercontent.com/10448770/59533341-0a495380-8ea0-11e9-991f-9e6ba294a59e.png">

