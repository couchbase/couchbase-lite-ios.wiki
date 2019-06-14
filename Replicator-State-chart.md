Vertical to Horizontal state transition

States       |Stopped|Stopping|Suspended|Suspending|Unsuspending|Started|Starting
-------------|-------|--------|---------|----------|------------|-------|--------
Stopped      |0      |0       |0        |0         |0           |0      |1
Stopping     |1      |0       |0        |0         |0           |0      |0
Suspended    |0      |1       |0        |0         |1           |0      |1
Suspending   |0      |1       |1        |0         |1           |0      |0
Unsuspending |0      |1       |0        |1         |0           |0      |0
Started      |0      |1       |0        |1         |0           |0      |0
Starting     |0      |1       |0        |1         |0           |1      |0