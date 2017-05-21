## Overview

***

This is a C# application that uses the Microsoft Speech API to say phrases and recognize when they are spoken.  A GUI wrapper provides a convenient interface for testing and viewing status.  The application includes a UDP server which can accept commands to say phrases and recognize them.  It can be used in standalone mode or with any other application.

## Command Line Parameters

The default IP settings for the UDP server are 127.0.0.1 for a partner applications's IP address, 60000 for the receiving port, and 60001 for the transmission port.  These settings can be changed with command line parameters.

    speechmanager.exe <IP address> <RX port> <TX port>

## Server Commands

* `cancel` -- Halts a recognition that's in progress.
* `load <phrase>` -- Load a phrase for repetition and recognition.  No quotes are necessary.  Use single spaces.
* `say <phrase>` -- Repeat any text after the say command.  No quotes are necessary.  Use single spaces.
* `rec` -- Recognize loaded phrase.
* `repeat` -- Repeat loaded phrase.

![](https://github.com/mwgit00/cpox/blob/master/docs/cpox_speech_mgr.png)
