The POX project has examples of some useful techniques.

## Event-Driven State Machines

The application is a bunch of state machines.  Timeout events and task-completion events drive things.  The state machines are implemented with if-then-else statements.  There are other ways to make a state machine, but I like the if-then-else approach.  It's similar to following along in a state machine diagram:  "If I'm in state X and get event A then transition to state Y."

**Main Loop**

The main application loop is driven by the OpenCV frame acquisition and keyboard input handling.  Here is the flow:

1. Grab image.
2. Run face recognition.  Put its result in event list.
3. See if any other events occurred (messages from helper tasks).  Put them in event list.
4. Update state machine timers and check for timeouts.  Put them in event list.
5. Apply event list to state machines.
6. Check keyboard input with a 1ms wait.  Put any keypress in event list (for next iteration).
7. Go to Step 1.

**Face Monitoring Mode**

At start-up, the application opens a window showing the live camera view with boxes drawn around a face and eyes if they have been detected.  A keypress can activate face monitoring mode.  It checks for continued detection of face and eyes.  If they haven't been detected for several seconds, an external action is triggered.

![](https://github.com/mwgit00/pox/blob/master/docs/fsm_face.png)

**Listen-and-Repeat Mode**

While the face monitoring state machine is running, a "Listen-and-Repeat" mode can be enabled.  In this mode, the application periodically speaks phrases and waits for them to be repeated back.

![](https://github.com/mw0868/pox/blob/master/docs/pox_fsm_lar.png)

**Serial RX**

The application can communicate with an external serial device.  The protocol and device don't really matter for this demo.  The code just provides a starting point for working with a serial port.  For the sake of example, the serial device has a binary command format with an initial address byte, then a size byte, and finally 1-8 data bytes.  Here is the state machine for receiving incoming serial bytes and extracting commands from it:

![](https://github.com/mw0868/pox/blob/master/docs/fsm_cmd_rx.png)

## Python Threads (Daemons)

There are daemons for the following:

* Text-to-speech
* Speech recognition
* Serial TX
* Serial RX

The daemons can receive commands through a Queue and pass back events to the main app through a Queue.  Daemons are easy to set up and tear themselves down automatically when the application ends.  Was using daemon threads the best way to go?  Dunno.  Seems to work though.

## Python Unit Tests

Any source file starting with "test" is a unit test.  There are tests for the state machines and serial stuff.  It's not a very big suite of tests.  I just wanted to try out Python's built-in unit test stuff.  This is the standard command to run all unit tests in a folder:

    python -m unittest discover

The tests for the serial RX state machine will fail if you don't have a serial device that supports the same command format.

## Monitor Window and Key Options

After being launched from the console, the application displays the live camera view in a window.  Boxes are drawn around detected facial features.  Status displays in the upper left display details for the current operating mode.  The application can be controlled by clicking in the window to gain focus and then entering key presses.  The control keys are listed below.  This is also the help menu that is displayed in the console when "?" is pressed.

    ? - Display help.
    1 - Toggle eye detection.
    2 - Toggle smile detection.
    g - Go. Restarts monitoring.
    h - Halt. Stops monitoring and any external action.
    L - Start scripted speech mode.  Only valid when monitoring.
    M - Make MOV movie file from recorded video frames.
    s - (Test) Say next phrase from file.
    r - (Test) Recognize phrase that was last spoken.
    Q - Quit.
    V - Toggle video recording.
    ESC - Quit.
