The following instructions describe how to set up the build environment, retrieve the source code and lastly build OpenTX on a Apple IOS machine. 

## Install packages

To start with a number of tools and libraries have to be installed.  

### GCC-ARM tools >> https://launchpad.net/gcc-arm-embedded  
Get gcc-arm-non...mac.tar.bz2

double click to expand 
Then in a terminal window 
```text
sudo  mv -v gcc-arm-none-eabi-4_8-2013q4/ /usr/local/bin/gcc-arm-none-eabi/
```
Alter the path (the command is for BASH, you will need to adapt for other shells)
```text
echo 'export PATH=$PATH:/usr/local/bin/gcc-arm-none-eabi/bin/'  >> ~/.bash_profile
```

### CrossPack AVR for OSX >> http://www.obdev.at/products/crosspack/index.html

### Get & install Homebrew >>http://brew.sh (this is to install qmake)

Install homebrew by pasting this line in terminal (not as root) :  

```text
ruby -e "$(curl -fsSL https://raw.github.com/Homebrew/homebrew/go/install)"
```
Answer 'yes' to xCode command line tools installation (you might have to install xCode on your system)
It is apple IDE a great tool which is free

### Installing PyQt4 on OSX
http://www.noktec.be/python/how-to-install-pyqt4-on-osx

Download SIP (configure, build and install according to link above)  
https://sourceforge.net/projects/pyqt/files/sip/sip-4.15.5/sip-4.15.5.tar.gz/download

Download PyQt4  
https://sourceforge.net/projects/pyqt/files/PyQt4/PyQt-4.10.4/PyQt-mac-gpl-4.10.4.tar.gz/download

To install SIP, go were you have downloaded the sip tar.gz and enter the folder and do 
```text
python configure.py -d /Library/Python/2.7/site-packages --arch x86_64
```
To Build pyQT **do not** follow the guidance from http://www.noktec.be/python/how-to-install-pyqt4-on-osx  

instead do:

```text
python configure-ng.py
```
(SIP might require tweaking on your system)
then 
```text
make
sudo make install
```


This is what you need to install to build binaries 
**The simulators do not build yet**

## Prepare the source code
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

## Build OpenTX Firmware
Command|Note
:---|:---
``make`` | This builds in a loadable 9x binary file (opentx.bin) with default selections
``make PCB=TARANIS``|This builds a loadable Taranis binary file
``make simu`` | **This does not work yet!** This results in an executable 9x simulator that can be started on the PC. To start it enter ``./simu``
``make simu TRANSLATIONS=SE`` | This results in an executable 9x simulator with Swedish texts that can be started on the PC. Enter ``./simu`` to start it
``make simu PCB=TARANIS`` | This results in an executable Taranis simulator that can be started on the PC. To start it enter ``./simu``
``make clean`` | Remove compiled files and directories. Good to use when you have messed something up and want a clean start

Play around with the different build options. You find them listed in the [[OpenTX Compilation Options]] page.