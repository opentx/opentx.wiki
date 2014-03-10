The following instructions describe how to set up the build environment, retrieve the source code and lastly build OpenTX on a Linux machine. Instructions have been made for and and tested on Fedora 20 and Mint 16, since these distributions use different package handlers.

Fedora is the official build environment.

## On Fedora
**A word of warning - The default Fedora arm-none-eabi-gcc packages are installed below. They will build a Taranis binary, but the binary will not work in the radio. Work is ongoing to find out why. Manually installing arm-none-eabi-gcc from launchpad.net like described for Debian/Ubuntu/Mint does seem to work**   

To start with a number of tools and libraries have to be installed. Install them by executing the following command line:

```text
yum install git gcc gcc-c++ avr-gcc-c++ arm-none-eabi-gcc-cs-c++ arm-none-eabi-newlib PyQt4 fox-devel avr-libc  
```
This is all you need to do to be able to build transmitter simulators and binaries for all radios on Fedora.
 
## On Linux Mint

```text
sudo apt-get install gcc gcc-avr avr-libc build-essential libfox-1.6-dev
```

This is what you need to install to build transmitter simulators and binaries for the 9x and 9xr radios.
You can also build a simulators for the ARM equipped radios, like the Taranis, but you will need some additional components to build the binaries since Taranis has another processor than the 9x. To compile Taranis binaries you need to install both the 9x tool chain from above  and and an ARM tool chain. You do not need the ARM tool chain if you do not intend to build Taranis binaries. The ARM libraries are not available in the normal repository. The easiest way to install them is to fetch them directly from this location: https://launchpad.net/gcc-arm-embedded.
  
### Do not use version 4.8 or later
In December 2013 version 4.8 of the package was released and this version caused problems. Until the problems are solved you must use version 4.7 from September 2013. 

Look for and download a file called **gcc-arm-none-eabi-4_7-2013q3-20130916-linux.tar.bz2**

Now change to the download directory. Then unpack the file and move it to where you want it. The last thing to do is to add it to the environment variable. Here are the commands that are needed:

```text
tar xjvf gcc-arm-none-eabi-4_7-2013q3-20130916-linux.tar.bz2  
sudo mv gcc-arm-none-eabi-4_7-2013q3 /opt/ARM  
echo "PATH=$PATH:/opt/ARM/bin" >> /home/"$(whoami)"/.bashrc  
source /home/"$(whoami)"/.bashrc
```

Check that the path works by checking the version of the installed software

```text
arm-none-eabi-gcc --version
```

If you are using 64 bit Linux you will get the following error message:

```text
-bash: /opt/arm-2013.05/bin/arm-none-eabi-gcc: No such file or directory
```

The reason is that the ARM tool chain is 32-bit. For 64 bit system, 32 bit libc and libncurses are required to run the ARM tools. Installing these 32-bit libraries on 64-bit Linux is outside of the scope of this tutorial. Here is a link to get you going: [How to use the Mentor Graphics Sourcery ARM toolchain on 64-bit Debian Wheezy](http://www.tomjstokes.com/2013/08/07/how-to-use-the-mentor-graphics-sourcery-arm-toolchain-on-64-bit-debian-wheezy/)

When you have installed the needed 32-bit libraries, or if you are on a 32-bit Linux system, you should get the following version info:

```text
arm-none-eabi-gcc (GNU Tools for ARM Embedded Processors) 4.7.4 20130913 (release) [ARM/embedded-4_7-branch revision 202601]
Copyright (C) 2012 Free Software Foundation, Inc.
This is free software; see the source for copying conditions.  There is NO
warranty; not even for MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.
```

You are now able to build also Taranis binaries on Linux Mint.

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
``make simu`` | This results in an executable 9x simulator that can be started on the PC. To start it enter ``./simu``
``make simu TRANSLATIONS=SE`` | This results in an executable 9x simulator with Swedish texts that can be started on the PC. Enter ``./simu`` to start it
``make simu PCB=TARANIS`` | This results in an executable Taranis simulator that can be started on the PC. To start it enter ``./simu``
``make clean`` | Remove compiled files and directories. Good to use when you have messed something up and want a clean start

Play around with the different build options. You find them listed in the [[OpenTX Compilation Options]] page.
