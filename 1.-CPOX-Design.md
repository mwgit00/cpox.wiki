The CPOX project uses multiple threads, event queues for thread communication, and event-driven state machines to implement control loops.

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

The application can communicate with an external serial device.  The protocol and device don't really matter for this demo.  The code just provides a starting point for working with a serial port.  For the sake of example, the serial device has a 3-character ASCII text command format with an initial header character 'C', then a command digit (0-3), and finally a value character (a-y).  A response has a similar format but begins with 'R'.  Here is the state machine for receiving incoming serial bytes and extracting commands from it:

![](https://github.com/mw0868/pox/blob/master/docs/fsm_cmd_rx.png)

## Threads

There are separate application threads for the following tasks:

* Main loop
* UDP RX from Speech Manager
* UDP TX to Speech Manager
* COM port RX and TX

The threads can receive commands through a Queue and pass back events to the main app through a Queue.

## Monitor Window and Key Options

After being launched from the console, the application displays the live camera view in a window.  Boxes are drawn around detected facial features.  Status displays in the upper left display details for the current operating mode.  The application can be controlled by clicking in the window to gain focus and then entering key presses.  The control keys are listed below.  This is also the help menu that is displayed in the console when "?" is pressed.

    Q - Quit.
    ? - Display help.
    1 - Toggle eye detection.
    2 - Toggle smile detection.
    g - Go. Restarts monitoring.
    h - Halt. Stops monitoring and any external action.
    L - Toggle listen-and-repeat mode.
    V - Toggle video recording.
    > - Digital zoom in.
    < - Digital zoom out.
    . - Reset digital zoom.
    [ - Digital pan left if zoomed in.
    ] - Digital pan right if zoomed in.
    { - Digital tilt up if zoomed in.
    } - Digital tilt down if zoomed in.
    = - Reset digital pan tilt.
    ) - Increase smile threshold.
    ( - Decrease smiile threshold.
    s - (Test) Say next phrase from file.
    r - (Test) Recognize phrase that was last spoken.
    Z - (Test) Activate external output for half-second.
    ESC - Quit.
