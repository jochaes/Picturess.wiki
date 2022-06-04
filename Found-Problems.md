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
