The following instructions describe how to set up the build environment, retrieve the source code and lastly build OpenTX on a Apple IOS machine. 

## Install packages

To start with a number of tools and libraries have to be installed.  

### CrossPack AVR for OSX >> http://www.obdev.at/products/crosspack/index.html

### Get & install Homebrew >>http://brew.sh
(this is to install qmake, the arm compiler, and pyqt)

Install homebrew by pasting this line in terminal (not as root) :  

```text
ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```
Answer 'yes' to xCode command line tools installation (you might have to install xCode on your system)
It is apple IDE a great tool which is free

### GCC-ARM tools and essential build tools

In a terminal window 
```text
brew tap PX4/homebrew-px4
brew update
brew install gcc-arm-none-eabi cmake homebrew/x11/fox dfu-util
```
If you get assertion errors in gcc during compilation try a different gcc version (e.g. ```brew remove gcc-arm-none-eabi``` and ```brew install gcc-arm-none-eabi-49```)

(Instructions based on [ArduPilot](http://dev.ardupilot.com/wiki/building-px4-with-make-on-mac/))

If you want to build Companion or the simulator also install Qt and SDL
```
brew install sdl qt5
```

### Installing Python and PyQt5 on OSX
In a terminal window 
```text
brew install python
brew install pyqt5 --with-python
```
This will install python, pyqt5 and sip, which pyqt depends on.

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

## Build OpenTX Firmware (2.1)
First go to the source directory:
```text
cd radio/src
```

Command|Note
:---|:---
``make`` | This builds in a loadable 9x binary file (opentx.bin) with default selections
``make PCB=TARANIS``|This builds a loadable Taranis binary file
``make simu`` | This results in an executable 9x simulator that can be started on the PC. To start it enter ``./simu``
``make simu TRANSLATIONS=SE`` | This results in an executable 9x simulator with Swedish texts that can be started on the PC. Enter ``./simu`` to start it
``make simu PCB=TARANIS`` | This results in an executable Taranis simulator that can be started on the PC. To start it enter ``./simu``
``make clean`` | Remove compiled files and directories. Good to use when you have messed something up and want a clean start

Play around with the different build options. You find them listed in the [[OpenTX Compilation Options]] page.

## Build OpenTX 2.2 Firmware (next)
Create a directory for the build, for example directly in the opentx folder
```
cd opentx
mkdir build
cd build
```
Run cmake with the configuration options pointing to OpenTX's source directory. You might adjust the path ```/usr/local/Cellar/qt5/5.6.0``` to match your local installation.

```
cmake -DPCB=XD9+ -DHELI=YES -DCMAKE_PREFIX_PATH=/usr/local/Cellar/qt5/5.6.0 ..
```

Build the firmware:

```
make -j4 firmware
```

If you want to build everything including the companion use 

```
make
```


# Building a release (for 10.9+)
* Install Xcode and Xcode command line tools
* Get QT and install it. Should create a dir like ``Qt/5.7/clang_64`` that has the QT libraries.

* Install build time only dependencies via homebrew (http://brew.sh):
         
          /usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
          brew install cmake pyqt pkg-config

* Build the dependencies that will later be included with Companion: libusb, libsdl and dfu-util. You need to build these by hand since Homebrew does not allow setting ``MACOSX_DEPLOYMENT_TARGET`` 
  * libusb
          
          wget https://github.com/libusb/libusb/releases/download/v1.0.20/libusb-1.0.20.tar.bz2
          export MACOSX_DEPLOYMENT_TARGET=10.9
          tar xfv libusb-1.0.20.tar.bz2
          cd libusb-1.0.20
          ./configure
          make
          sudo make install
          cd ..
          
   
  * dfu-util

          wget https://downloads.sourceforge.net/project/dfu-util/dfu-util-0.9.tar.gz
          export MACOSX_DEPLOYMENT_TARGET=10.9
          tar xfv dfu-util-0.9.tar.gz
          cd dfu-util-0.9
          ./configure
          make 
          sudo make install
  * libSDL

          wget https://www.libsdl.org/release/SDL-1.2.15.tar.gz
          tar xfv SDL-1.2.15.tar.gz
          export MACOSX_DEPLOYMENT_TARGET=10.9
          cd SDL-1.2.15
          wget 'https://bugzilla-attachments.libsdl.org/attachment.cgi?id=1320' -O patch1
          wget 'https://bugzilla-attachments.libsdl.org/attachment.cgi?id=1324' -O patch2
          wget 'https://hg.libsdl.org/SDL/raw-rev/91ad7b43317a' -O patch3
          patch -p1 < patch1
          patch -p1 < patch2
          patch -p1 < patch3
          ./configure --without-x 
          make
          sudo make install

* (Optional) Check libraries/binaries for the minimal OS X version

          otool -l /usr/local/lib/libusb-1.0.0.dylib |grep -A 3 MIN_MACOS
                cmd LC_VERSION_MIN_MACOSX
            cmdsize 16
            version 10.9
                sdk 10.11

* Clone OpenTX

          git clone -b next https://github.com/opentx/opentx ~/opentx

* Build release

          mkdir -p ~/out/
           ~/opentx/tools/build-companion.sh ~/opentx ~/out/ test

* in `~/out/` a complete dmg should be present (```opentx-companion-2.2.0test.dmg```)