# POX Goodies

The POX project has examples of some useful techniques.

## Event-Driven State Machines

Timeout events and task-completion events drive state machines. 

## Python Threads (Daemons)

There are daemons for the following:

* Text-to-speech
* Speech recognition
* Serial TX
* Serial RX

Was using daemon threads the best way to go?  Dunno.  Seems to work though.

## Python Unit Tests

Any source file starting with "test" is a unit test.  There are tests for the state machines and serial stuff.  It's not exhaustive by any means.  I just wanted to try out the unit test stuff.  This will run them all:

    python -m unittest discover