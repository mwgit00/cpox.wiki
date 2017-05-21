## Console

A console application launches the control loop and a monitor window.  The console displays text status but no other interaction is done through the console.  The text messages can be useful for troubleshooting.

## CPOX Monitor Window

After being launched from the command line, the application displays the live camera view in a **CPOX Monitor** window.  Boxes are drawn around detected facial features.  Status displays in the upper left of the window show details for the current operating state.

![](https://github.com/mwgit00/cpox/blob/master/docs/cpox_monitor_scr.png)

## Key Options

The application can be controlled by clicking in the **CPOX Monitor** window to gain focus and then by entering key presses.  The control keys are listed below.  This is also the help menu that is displayed in the console when "?" is pressed.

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
