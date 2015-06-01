The POX project has examples of some useful techniques.

## Event-Driven State Machines

Timeout events and task-completion events drive state machines.  The main application loop is driven by the OpenCV frame acquisition and keyboard input handling.  Here is the flow:

1. Grab image
2. Run face recognition
3. See if any other events occurred
4. Apply events to state machines
5. Check keyboard input
6. Go to Step 1.

## Python Threads (Daemons)

There are daemons for the following:

* Text-to-speech
* Speech recognition
* Serial TX
* Serial RX

The daemons can receive commands through a Queue and pass back events to the main app through a Queue.  Was using daemon threads the best way to go?  Dunno.  Seems to work though.

## Python Unit Tests

Any source file starting with "test" is a unit test.  There are tests for the state machines and serial stuff.  It's not exhaustive by any means.  I just wanted to try out the unit test stuff.  This will run them all:

    python -m unittest discover