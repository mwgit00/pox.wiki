## Welcome to the POX wiki!


***

Why is it called POX?  That's short for **P**ython **O**penCV E**X**ample.  This project was just an excuse to play with OpenCV and a variety of Python libraries.

My development system:

* Mac OS X El Capitan 10.11.4
* Python 2.7.10
* XCode installed
* PyCharm IDE
* OpenCV 2.4.10

The application runs a loop that looks for a user's face and eyes.  It can also say phrases and listen for them to be repeated (listen-and-repeat mode).  It displays a window with the live camera video.  The display includes boxes drawn around the face and eyes along with status info.  It can detect if it loses eye contact with the user for several seconds.  It also detects failures to repeat the expected phrases.  If the user avoids eye contact, or there are three failures in a row in listen-and-repeat mode, the application will send a command over the serial port to an external device.

I recently added smile detection but it's a little flaky so I added a way to enable/disable it.

Admittedly, this application as currently written is kinda pointless.  But it could be a good starting point for your own robotics or computer vision project.  It shows how to make a bunch of different tasks work together.  If you don't want any of the speech or serial stuff, feel free to disable or hack out those chunks out of the code.

(There may also be some bugs in the speech recognition logic, especially if a face recognition failure occurs while waiting for the phrase to be repeated.)

***

### Libraries

It uses **Python OpenCV** for face/eye recognition and displaying a GUI window.  I used the following instructions to install it.  As I recall, it went smoothly.  Hopefully the process will work for you too.

http://www.jeffreythompson.org/blog/2013/08/22/update-installing-opencv-on-mac-mountain-lion/

It uses **pyserial** to send and receive commands through a serial port.  I used a Keyspan USA19HS USB-A to Serial (RS-232) Adapter (Mac/PC) to give my Mac a serial port.

http://pyserial.sourceforge.net/

I attempted to use **pyttsx** to make the computer talk.  It seems to have issues on the Mac.  So I just used the Mac's built-in "say" system call instead.  If you try to get this running on another OS, you may be able to use that library.  Here is the link:

https://pypi.python.org/pypi/pyttsx/1.1

It uses **SpeechRecognition** to listen for phrases.  It can capture some audio, convert it to a usable file format, and ship it off to the Google API which does the recognition, and sends a result back.  The latency is quite noticeable.  You'll also have to install a lot of other stuff to make that work (details below).  I didn't experiment with all the tuning parameters, but it still seems to work well in a quiet room.  Here is the link:

https://pypi.python.org/pypi/SpeechRecognition/

The latest version of that package supports some other text-to-speech APIs, but I've only tried the Google one.

### Cascades

You'll need to find these OpenCV cascade files.  They're used for face, eye, and smile recognition.  I didn't add them to my repository.  They are part of the OpenCV installation.  You can copy them to the same folder with the source code or modify the code to use a path to the installed files.

    haarcascade_eye_tree_eyeglasses.xml
    haarcascade_frontalface_alt.xml
    haarcascade_smile.xml

### Python Virtual Environments

Using Python OpenCV in a virtual environment can come in handy.  I found steps to set that up after doing some googling.  After installing Python OpenCV system-wide, I had to open a terminal and do these steps to set up my virtual environment (where virtopencv is just an example of virtual environment name):

    virtualenv virtopencv
    cd virtopencv
    cp /usr/local/lib/python2.7/dist-packages/cv* ./lib/python2.7/site-packages/
    ./bin/pip install numpy
    source bin/activate

Then I issued the following commands to see if it worked.  You'll get errors if there's a problem.

    python
    import cv

### Speech Recognition

Here are some of the hoops I had to go through to install the SpeechRecognition stuff.  All the steps are mentioned in its documentation page but I have also described them here with additional details.

    pip install SpeechRecognition

I had to install the **flac** command line tool.  It's used to convert captured audio into something that the Google API can process.  On my Mac, I used:

    brew install flac

Then I needed to install **PortAudio**.

http://www.portaudio.com/

I downloaded the **pa_stable_v19_20140130.tgz** file and followed the instructions.

    ./configure && make
    sudo make install

Finally, I just downloaded the installer for **pyaudio** and ran it.

https://people.csail.mit.edu/hubert/pyaudio/

I recently started getting messages like this:

    2015-12-13 18:48:03.579 python[1721:122212] 18:48:03.579 WARNING:  140: This application, or a
    library it uses, is using the deprecated Carbon Component Manager for hosting Audio Units. Support
    for this will be removed in a future release. Also, this makes the host incompatible with version 3
    audio units. Please transition to the API's in AudioComponent.h.

I don't know which particular piece is causing that.  It might be **PortAudio** since it's kinda old.

I had some difficulty when upgrading **PyAudio** to 0.2.9.  When I built the **PortAudio** library, I created a separate directory for it.  I think I manually copied its **portaudio.h** to /usr/local/include.  To do the upgrade, I also had to create a symbolic link to its **pa_mac_core.h** in /usr/local/include.  Then I had to run this gory instruction which I found on the web:

    sudo pip install --upgrade --global-option='build_ext' --global-option='-I/usr/local/include' --global-option='-L/usr/local/lib' PyAudio

***

### Not Using a Mac?

From what I read, non-Mac versions (or workarounds) exist for everything here.  You could probably get a very similar application running on Windows or Linux after a few code changes.  But I've only tried the Mac stuff.  So you're on your own.  Good luck!

