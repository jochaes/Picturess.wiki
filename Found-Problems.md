# Problem Log for Picturess
Hi! This will be the place to document all encountered problems when developing this app. 
All problem logs will follow this draft: 
Problem: 
Date: 
Description: 
How the problem was solved: 


## Tinify's Api is not working when using pyinstaller to create the app 
### Fri 3 Jun 2022
When running the script using python there is no problem, everything is working as it normally does, the Api is compressing and Pil is watermarking the images as expected.
So, I run the pyinstaller command to create the "one file" script, so the app can work as a standalone, and everything looks great, the app is running, and it works nice, but the API is not working, it says there is a connection problem, so I guess there must be a problem with internet connection and the standalone app. Maybe pyinstaller can't use internet.. 
Well I can certainly work with internet, I added some code to test if it can make http request and the app can do it, but the API is not working. 


After a long time trying to fix the problem u found this: https://stackoverflow.com/questions/71573606/pyinstaller-exe-fails-in-image-reading
It's basically saying that some apis have a backend, so they can communicate with the service, but pyinstaller sometimes won't find the correct modules for the api, so we need to explicitly tell pyinstaller to find the correct modules and inport them into the stand alone app. using this: https://pyinstaller.readthedocs.io/en/stable/usage.html#cmdoption-collect-all the collect-all option 

And I had to run the --hidden-import for PIL 

**pyinstaller --onefile --windowed --noconfirm --icon=logo.ico --hidden-import=PIL --collect-all tinify --add-data "logo_w_letters.png:." Picturess.py**
 
# Pyinstaller not working on windows 
4/6/22
I was traying to use pyinstaller on windows, it did not work with the same command, so i searched the web and i found this: https://github.com/pyinstaller/pyinstaller/issues/3968
So I changed the command to this: 
**py -m PyInstaller --onefile --windowed --noconfirm --icon=logo.ico --hidden-import=PIL --collect-all tinify --add-data "logo_w_letters.png;." Picturess.py**
And the app works perfectly 


# Kivy GUI
d/m/y

8/7/22

A couple of weeks ago, I started to add a functional GUI to the app. There a a few options regarding qui libraries for python, but the one that standout the most was Kivy, very easy to use, has a lot of useful components and widgets, and most importantly, kivy uses a css-like design page, they call this the kivy design language, it is a file that contains all the instructions to create the user interface, this .kv file is called by the python script. 

So that was the first step, finding a good gui library, and with this, we can start to design and create a nice GUI for the app. 

For the design, I used Figma, at the beginning, but later found a nice Open Source Design app called [Penpot](https://penpot.app), I design a simple GUI, and use kivy to make it work. I found a lot of tutorials on YouTube, and of course the library documentation, but mostly I follow the steps listed in [this tutorial ](https://www.youtube.com/watch?v=l8Imtec4ReQ&t=6467s). 
So now we have a nice GUI for the app, and it works great, and looks neat. Now, a couple of things, Kivy is a cross-platform framework, that means, kivy can work on windows/Mac or linux, on their page, there are instructions to successfully make or create a standalone app, using pyinstaller, the instructions are a little bit confusing, but I found [this tutorial ](https://www.youtube.com/watch?v=NEko7jWYKiE&t=125s), and thankfully, now I can create an executable file for windows and Mac, there are a couple of things that I need to workout with the Mac executable file, regarding certificates, but this app will most certainly be use in a windows environment, and in that department, everything works nicely. 

Now, before all this, the last time I had a problem, with the executable file, on windows, turns out, the app was detected as a malware, so for instance, when someone downloaded the app, from GitHub, it automatically was deleted by the antivirus program on windows, so after a couple of night trying to solve that, I found [this little guide](https://python.plainenglish.io/pyinstaller-exe-false-positive-trojan-virus-resolved-b33842bd3184), and it is very useful information, so long story short, when pyinstaller is making the executable files, there is a possibility, that pyinstaller adds some weird files from the last executable process, so, the solution that worked for me was to delete all executable files before using pyinstaller to create the new executable file, or distribution folder. 

With that on mind, thankfully, the newest version of the app can be dowloaded, and can work fine on windows, obviously, windows detects that the app is not from a trustworthy developer, but you only need to say yes, when you run the app the first time.  


So now, we have a app that works correctly and looks awesome. 

There a a couple of details, that I thing is necessary to share, when I was creating the GUI, and when creating the distribution executable files with pyinstaller. 

The first thing is that, kivy runs on its own "thread" so, when trying to use the tinify API, Kivy didn't like that, so I import and used the concurrent features from python and the clock and main thread scripts from kivy, so when a image is being compressed, python creates a new process for that, so it doesn't interfere with kivy's mainthread. 

This also interfere with tinter's file chooser, so I found another library called [Plyer](https://github.com/kivy/plyer/blob/master/docs/source/index.rst), and I solved that filechooser problem with that library, and also I used another proceses when searching for the image's folder. 

The other thing is regarding a certificate, so the Tinify's API, use a library to send and receive information from the web, that is http requests, so for this, the API use python's requests library, so I learned that when making these requests, the requests lib needs a certificate, normally this certificate lives in the library installation files, so it works great in production, but the thing is, running the distribution files, the library can't find the certificate. But pyinstaller, creates a folder named certifi, inside this folder, lives the certificate, that the library needs. Thanks to this [Stackoverflow's question ](https://stackoverflow.com/questions/46119901/python-requests-cant-find-a-folder-with-a-certificate-when-converted-to-exe)I solved the problem. 

Now the app is complete, and version 0.1.1 is out. 


# Kivy GUI - Issue Change Api Key 
d/m/y

14/7/22

Just a little thing I found out, when trying to add more widgets to a popup, with the popup widget, you can only add 1 widget, but then you can create a layout with the widgets that you want and add that layout to the popup. 
Also, there was a little problem with trying to add a text input to a popup widget, turns out that, the text input widget has the option "focus=true/false", so when the text input is created, if you start typing, you type automatically in the text input, but when trying to add a text input with that option to the popup, it didn't  work, you can't even type in it, so without that option, the user can type normally. This only happened when adding a text input with the option focus, to a popup. 
