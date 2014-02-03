The following instructions describe how to set up the build environment, retrieve the source code and lastly build OpenTX on a Linux machine. A completely blank machine running Linux Mint 15 (Olivia) has been used to verify the instructions. Almost any other Linux distribution should be usable, but it may be necessary to make slight adjustments due to other packages being installed as default.
## Set up the tool chain for 9x

A number of tools and libraries have to be installed. Install them by executing the following command line:

```text
sudo apt-get install gcc gcc-avr avr-libc build-essential libfox-1.6-dev
```

This is all you need to install to build transmitter simulators and binaries for the 9x and 9xr radios.
You can also build a simulators for the ARM equiped radios, like the Taranis, but you will need some additional components to build the binaries (more on that later).

## Retrieve the source code
The source code is hosted on GitHub. Fetch a copy of the latest stable version in a zip file frome [here](https://github.com/opentx/opentx/archive/master.zip).<br>
You can naturally set up git and fetch branches that are under development, but that is outside of the scope of this tutorial.

## Build OpenTX
Unpack the zip file you fetched. Navigate the file structure to the radio/src directory. You may now execute any of the following commands in that directory:

Command|Note
:---|:---
``make`` | This builds in a loadable 9x binary file (opentx.bin) with default selections
``make simu`` | This results in an executable 9x simulator that can be started on the PC. To start it enter ``./simu``
``make simu TRANSLATIONS=SE`` | This results in an executable 9x simulator with Swedish texts that can be started on the PC. Enter ``./simu`` to start it
``make simu PCB=TARANIS`` | This results in an executable Taranis simulator that can be started on the PC. To start it enter ``./simu``
``make clean`` | Remove compiled files and directories. Good to use when you have messed something up and want a clean start

Play around with the different build options. You find them listed in the [[OpenTX Compilation Options]] page.

## Build OpenTX binaries for Taranis
Taranis has another processor than the 9x. To compile Taranis binaries you need to install both the 9x tool chain from above  and and an ARM tool chain. You do not need the ARM tool chain if you do not intend to build Taranis binaries. The ARM libraries are not available in the normal repository. The easiest way to install them is to fetch them directly from this location: https://launchpad.net/gcc-arm-embedded.  
### Do NOT use version 4.8 or later!
In December 2013 version 4.8 of the package was released and this version causes problems. Until the problems are solved you must use version 4.7 from September 2013. 

Look for and download a file called **gcc-arm-none-eabi-4_7-2013q3-20130916-linux.tar.bz2**

Now change to the download directory. Then unpack the file and move it to the proper location. The last thing to do is to add it to the environment variable. Here are the commands that are needed:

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

You are now able to build Taranis binaries:

Command | Note
:---|:---
``make PCB=TARANIS``|This builds a loadable Taranis binary file