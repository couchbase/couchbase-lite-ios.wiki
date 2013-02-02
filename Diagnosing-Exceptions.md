If you hit an assertion failure or other exception in Couchbase Lite (or any other Cocoa code for that matter), here's how to capture information about it. This will make it a lot easier to debug.

## Enable a breakpoint on exceptions: ##

  1. Go to the breakpoints navigator in Xcode (or press Cmd-6)
  2. Press the `+` button at the bottom of the pane
  3. Choose "Add Exception Breakpoint…" from the pop-up menu
  4. In the breakpoint bubble that appears, change the top pop-up from "All" to "Objective-C"
  5. Press "Done".

You only need to do this once (per project); the breakpoint will be persistent. 

## Capture the backtrace: ##

From now on when an exception is thrown (in this project) you'll drop into the Xcode debugger. You can of course look at the stack in the debugger GUI, but to report the exception it's best to get a textual form of the stack backtrace. To do this, make the debugger console visible (the right-hand pane of the debugger) and enter "bt" at the "(gdb)" or "(lldb)" prompt. Then copy the output.