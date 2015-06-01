## Welcome to the POX wiki!

Why is it called POX?  That's short for Python OpenCV Example.  This project was just an excuse to play with OpenCV and a variety of Python libraries.

My system:
* Mac OS X (Yosemite 10.10.3)
* Python 2.7.6.

The application finds a user's face and displays the camera video with a box around the face and eyes.  It also speaks phrases and listens for them to be repeated.  What's that good for?  I don't know.  But I learned a lot.

**Libraries**

It uses Python OpenCV for face/eye recognition and a GUI window.  I used the following instructions.  Hopefully they'll work for you too.

http://www.jeffreythompson.org/blog/2013/08/22/update-installing-opencv-on-mac-mountain-lion/

It uses pyserial to send and receive commands through a serial port.

http://pyserial.sourceforge.net/

I attempted to use pyttsx to make the computer talk.  It seemed to have issues on the Mac so I just used a "say" system call instead.  Here is the link:

https://pypi.python.org/pypi/pyttsx/1.1

It uses SpeechRecognition to listen for phrases.  I never quite got all the kinks out, but it still seems to work pretty well.  Here is the link:
https://pypi.python.org/pypi/SpeechRecognition/

You'll have to install a lot of other stuff to make that work.

**Cascades**

You'll need to find these OpenCV cascade files and put them in the same folder with everything else:

    haarcascade_eye_tree_eyeglasses.xml
    haarcascade_frontalface_alt.xml

**Virtual Environments**

Using Python OpenCV in a virtual environment can come in handy.  I found steps to set that up online somewhere.  After installing Python OpenCV system-wide, I had to do this in virtual environment (where virtopencv is just an example of virtual environment name):

    virtualenv virtopencv
    cd virtopencv
    cp /usr/local/lib/python2.7/dist-packages/cv* ./lib/python2.7/site-packages/
    ./bin/pip install numpy
    source bin/activate

Then I ran this to see if it worked:

    python
    import cv

**Speech Recognition**

Here are some of the hoops I had to go through to install the SpeechRecognition stuff.

    pip install SpeechRecognition

Then I had to install the flac command line tool (Mac):

    brew install flac

I downloaded portaudio tgz file (followed docs).

    ./configure && make
    sudo make install

Then I just downloaded the installer for pyaudio and ran it.

https://people.csail.mit.edu/hubert/pyaudio/



