## Install Build Toolchain
You need to retrieve the following products ...
 * g++
 * [QT v4.7.4](http://qt.nokia.com/)
 * [cmake](http://www.cmake.org)
 * [Apache Xerces-C++ v2.8.0](http://xerces.apache.org/)
 * [xsdcxx](http://www.codesynthesis.com/projects/xsd)
 * [SDL v1.2](http://www.libsdl.org/)
 * [Phonon](http://phonon.kde.org/)

###Retrive packages on Ubuntu 11.04, 11.10, 12.04
All packages are retrieved by this command
```text
sudo apt-get install subversion gcc-avr avr-libc avrdude build-essential ruby libqtcore4  libqt4-dev qt4-qmake g++ cmake libxerces-c-dev xsdcxx libsdl1.2-dev libusb-1.0-0 libphonon-dev phonon libqtwebkit-dev
```
###Retrieve packages on Fedora - qtwebkit perhaps needs to be added!
On Fedora the following command retrieves all the needed packages
```text
sudo yum install qt qt-devel cmake patch xsd svn gcc-c++ sdl-devel phonon phonon-devel
```
##Set up the source code tree structure
The source code is hosted on GitHub. Fetch a copy of [the latest stable version in a zip file](https://github.com/opentx/opentx/archive/master.zip).  
You can naturally set up git and fetch branches that are under development, but that is outside of the scope of this tutorial.  
  
Unzip the code package at a location of your liking.  
Enter the opentx/companion folder and create a build folder here:  

```text
cd opentx/companion
mkdir lbuild
```

This folder is where you should build Companion. Building here avoids mixing temporary build files with the source code.
##Build Companion
In order to be able to build Companion a Makefile has to be created. You have to select if you are going to build a debug or release version.  
For a release version you enter:    

```text
cd lbuild
cmake ../src
```
Alternatively, for a debug version you enter:

```text
cd lbuild
cmake  -D CMAKE_BUILD_TYPE=Debug ../src
```
In either case we are now ready to compile Companion  

```text
make clean
make
```

When the build process completes (with no show-stopping errors!) you will have a binary file named "companion".  

You start Companion like this:

```text
./companion
```

##Enable non-root use of USBASP programmer
If you intend to use an USBASP device to communicate to Atmel equiped radios (the 9x and 9XR), you have to enable AVRDUDE to run without root priviliges.  
If you do not do this you will always have to run Companion with root priviliges, which is not a good practice.    
Plug in the programmer and run  

```text
lsusb | grep libusb
```

You should get a line like this:

```text
Bus 003 Device 002: ID 16c0:05dc VOTI shared ID for use with libusb
```

Notice the two numbers after ID XXXX:YYYY  
In next command replace XXXX and YYYY with the numbers.  

```text
sudo echo 'SUBSYSTEM=="usb", ATTR{idVendor}=="XXXX", ATTR{idProduct}=="YYYY", GROUP="adm", MODE="0666"' > /etc/udev/rules.d/10-usbasp.rules
```

then execute  

```text
sudo restart udev
```

##Joystick support
Companion does support joystick for firmware simulator control.  
The latest version of SDL by default uses a device that cannot be calibrated properly by the OS.  
To avoid problems use the following command before launching Companion:

```text
export SDL_JOYSTICK_DEVICE=/dev/input/js0
```
Where js0 is your joystick / RC Sim adapter.   
or write

```text 
SDL_JOYSTICK_DEVICE=/dev/input/js0
``` 

in /etc/environment  

In Companion you will have two joysticks. Choose the first one.  
If you experience calibration problems, have a look to the jscal utility.  

calibrating:  

```text 
jscal -c /dev/input/js0
``` 

directory for storing:  

```text 
mkdir /var/lib/joystick
``` 

store the calibration:  

```text
jscal-store /dev/input/js0
``` 
