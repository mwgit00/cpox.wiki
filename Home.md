## Welcome to the CPOX wiki!

***

Why is it called CPOX?  That's short for **C#/C++** version of the old **P**ython **O**penCV E**X**ample.  This project was just an excuse to play with the latest OpenCV release, C#, C++11, and the Microsoft Speech API.

My development system:

* Windows 7
* Microsoft Visual Studio 2015 Community Edition
* Pre-built OpenCV 3.2 DLLs

The application runs a loop that looks for a user's face, eyes, and smile.  A C# application runs a UDP server that accepts commands to say phrases and listen for them to be repeated (listen-and-repeat mode).  A monitor window displays live camera video.  The display includes boxes drawn around the face and eyes along with status info.  It can detect if the user has lost eye contact for several seconds.  It also detects failures to repeat the expected phrases.  If the user avoids eye contact, or there are three failures in a row (strikes) in listen-and-repeat mode, the application will send a command over the serial port to an external device.

I recently added smile detection but it's a little flaky so I added a way to enable/disable it and adjust its sensitivity.  Eye detection can also be enabled or disabled.

Admittedly, this application as currently written is kinda pointless.  It's really just a toy for trying out some new programming tricks.  But it could be a good starting point for your own robotics or computer vision project.  It shows how to make a bunch of different tasks work together.  If you don't want any of the speech or serial stuff, feel free to disable or hack out those chunks out of the code.

### Cascades

You'll need to find these OpenCV cascade files.  They're used for face, eye, and smile recognition.  I didn't add them to my repository.  They are part of the OpenCV installation.  You can copy them to the same folder with the source code or modify the code to use a path to the installed files.

    haarcascade_eye_tree_eyeglasses.xml
    haarcascade_frontalface_alt.xml
    haarcascade_smile.xml
