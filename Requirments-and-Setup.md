# Requirements for Sonic 2 Titlecard Code Generator in Python 3

* python 3.6 or later
* `tkinter`
* `customtkinter`
* `re`
* `sys`
* A command line (or a batch/sh script for you people who don't want to use that)

# Running the application

Before I tell you how to start the program, let me define which scripts run what.

`s2tcgCLI.py` CLI version  
![Screenshot from 2023-01-22 06-23-03](https://user-images.githubusercontent.com/94720060/216194288-fba859cf-9e91-4530-962b-69eecc8c1fd8.png) 

`s2tcgGUI.py` GUI version  
![GUI](https://user-images.githubusercontent.com/94720060/216194243-36ac67bf-06d8-4e24-9163-1cba4f87dee1.png)

In your command line, in the directory that the script is in, run either 


`python3 s2tcgCLI.py` or `python3 s2tcgGUI.py` or you can make it executable via `chmod +x s2tcgGUI.py` for Linux (should mostly work for MacOS)

or 

`python s2tcgCLI.py` or `python s2tcgGUI.py` for Windows

**This content can also be done in batch or shell scripts**

With that all done, you can start to _enjoy_ Sonic 2 Titlecard Code Generator in Python 3