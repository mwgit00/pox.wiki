## Welcome to the POX wiki!

Why is it called POX?  That's short for Python OpenCV Example.  This project was just an excuse to play with OpenCV and a variety of Python libraries.

My development system:

* Mac OS X Yosemite 10.10.3
* Python 2.7.6.
* XCode installed
* PyCharm IDE

The application runs a loop that looks for a user's face and eyes.  It can also say phrases and listen for them to be repeated.  It displays a window with the live camera video.  The display includes boxes drawn around the face and eyes along with status info.  It can detect if it loses eye contact with the user for several seconds.  It also counts how many times the user doesn't repeat the expected phrases.  The application can also communicate with an external device through a serial port.

Admittedly, this application as currently written is kinda pointless.  But it could be a good starting point for your own robotics or computer vision project.  If you don't want any of the speech or serial stuff, feel free to disable or hack out those chunks out of the code.

### Libraries

It uses **Python OpenCV** for face/eye recognition and displaying a GUI window.  I used the following instructions to install it.  As I recall, it went smoothly.  Hopefully the process will work for you too.

http://www.jeffreythompson.org/blog/2013/08/22/update-installing-opencv-on-mac-mountain-lion/

It uses **pyserial** to send and receive commands through a serial port.  I used a Keyspan USA19HS USB-A to Serial (RS-232) Adapter (Mac/PC) to give my Mac a serial port.

http://pyserial.sourceforge.net/

I attempted to use **pyttsx** to make the computer talk.  It seemed to have issues on the Mac so I just used the built-in "say" system call instead.  If you try to get this running on Windows, you may still need to use that library.  Here is the link:

https://pypi.python.org/pypi/pyttsx/1.1

It uses **SpeechRecognition** to listen for phrases.  It can capture some audio, convert it to a usable file format, and ship it off to the Google API which does the recognition, and sends a result back.  The latency is quite noticeable.  You'll also have to install a lot of other stuff to make that work (details below).  I didn't experiment with all the tuning parameters, but it still seems to work well in a quiet room.  Here is the link:

https://pypi.python.org/pypi/SpeechRecognition/

### Cascades

You'll need to find these OpenCV cascade files.  I didn't add them to my repository.  They are part of the OpenCV installation.  You can copy them to the same folder with the source code or modify the code to use a path to the installed files.

    haarcascade_eye_tree_eyeglasses.xml
    haarcascade_frontalface_alt.xml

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

Here are some of the hoops I had to go through to install the SpeechRecognition stuff.  All the steps are mentioned in its documentation page but I have also described them here.

    pip install SpeechRecognition

Then I had to install the **flac** command line tool (Mac):

    brew install flac

Then I needed to install PortAudio.

http://www.portaudio.com/

I downloaded the **pa_stable_v19_20140130.tgz** file and followed the instructions.

    ./configure && make
    sudo make install

Then I just downloaded the installer for pyaudio and ran it.

https://people.csail.mit.edu/hubert/pyaudio/

### Not Using a Mac?

From what I read, non-Mac versions (or workarounds) exist for everything here.  But I've only tried the Mac stuff.  So you're on your own.  Good luck!

