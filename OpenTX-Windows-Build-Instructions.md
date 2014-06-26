## A word of warning 2014-06-26 
Things have recently changed in the build files that have broken the environment described below. These instructions no longer work to set up a working environment for several variants of the firmware.

Use Linux instead.

## The Super Short Version
* Install gcc-arm-none-eabi, winavr, Yagarto, python, and PyQT4 packages.
* Add the python folder to your PATH
* Install a git client and use it to clone the https://github.com/opentx/opentx repository
* run make in the opentx/radio/src folder

## The Longer Version  
### Install the build tools

Fetch and install [gcc-arm-none-eabi-4.8](https://launchpad.net/gcc-arm-embedded/4.8/4.8-2013-q4-major/+download/gcc-arm-none-eabi-4_8-2013q4-20131204-win32.exe). This is the tools needed to compile for the more advanced processors in the Taranis and Sky9x boards.

Fetch and install winavr, which is  is a suite of executable, open source software development tools for the Atmel AVR series of RISC microprocessors hosted on the Windows platform. This is what is used for the processors in 9x and 9xr. Use this [SourceForge download link](http://sourceforge.net/projects/winavr/files/WinAVR/20100110/WinAVR-20100110-install.exe/download) 

Fetch and install Yagarto (Yet Another Gnu Arm Toolchain). Here is link to the [the SourceForge project page](http://sourceforge.net/projects/yagarto/).

Fetch and install Python 3.3.4. Python is a popular scripting language. The OpenTX build environment uses it for specialized tasks like converting bitmaps between different formats and parsing text files.Here is a link to [Pythons download page](http://www.python.org/downloads/).  
After the installation **you must add the python program folder to your path**. If you do not the build process will not find python and terminate.

Fetch and install PyQT4. QT4 is used to convert bitmaps. Use this link to [the SourceForge download page](http://sourceforge.net/projects/pyqt/files/PyQt4/)

Fetch and install a git client. If you want to use git from the command line you can get it from the official page on [github](http://msysgit.github.io/).  

If you prefer a graphical client you have many alternatives. One favorite being [SmartGit/Hg](http://www.syntevo.com/smartgithg/). This is a commercial tool that is free of charge for use with open source projects use like OpenTX.

### Prepare the source code
The following text assumes that you have chosen to install command line git. You can naturally do the same in a graphical client.  

Navigate to wherever you want to store the source code. Issue the following command (it will take quite a while to complete):

```text
git clone https://github.com/opentx/opentx
```

Git has now built a cloned OpenTX repository for you. The first thing you should do is to select which branch of the repository you want to use.    
If you want the latest stable release you should check out master:

```text
cd opentx
git checkout master
```

If you want the bleeding edge development you should check out next:

```text
cd opentx
git checkout next
```

### Build OpenTX Firmware
Command|Note
:---|:---
``make`` | This builds in a loadable 9x binary file (opentx.bin) with default selections
``make PCB=TARANIS``|This builds a loadable Taranis binary file
``make simu`` | This results in an executable 9x simulator that can be started on the PC. To start it enter ``./simu``
``make simu TRANSLATIONS=SE`` | This results in an executable 9x simulator with Swedish texts that can be started on the PC. Enter ``./simu`` to start it
``make simu PCB=TARANIS`` | This results in an executable Taranis simulator that can be started on the PC. To start it enter ``./simu``
``make clean`` | Remove compiled files and directories. Good to use when you have messed something up and want a clean start

Play around with the different build options. You find them listed in the [[OpenTX Compilation Options]] page.