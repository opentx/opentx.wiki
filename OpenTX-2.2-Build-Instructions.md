See also [[Companion Linux Build Instructions]]

OpenTX 2.2 uses cmake for all parts of the project (radio firmware and Companion). **In addition** to the packages required by the previous versions of OpenTX a Qt5 development environment is needed.

### On Ubuntu 14.04 following packages need to be installed:
```text
sudo apt-get install qt5-default qttools5-dev-tools qtmultimedia5-dev qttools5-dev
```

### On MAC OS X the following packages need to be installed:
```text
brew install qt5
```
If cmake complains about qt5 you have to add the path to qt5 libs - the example from below with -DCMAKE_PREFIX_PATH added:
```
opentx/build-taranis-debug $ cmake -DPCB=X9D+ -DGVARS=YES -DLUA=YES -DDEBUG=YES -DCMAKE_BUILD_TYPE=Debug ../
 -DCMAKE_PREFIX_PATH=/usr/local/Cellar/qt5/5.6.1-1
```
you can find the path with:
```
opentx/build-taranis-debug $ brew info qt5
qt5: stable 5.6.1-1 (bottled), HEAD [keg-only]
Version 5 of the Qt framework
https://www.qt.io/
/usr/local/Cellar/qt5/5.6.1-1 (7,494 files, 315.6M)
```

## OpenTX 2.2 compilation

### Preparation of build directory
* create a new folder inside `opentx` folder (which contains folders `companion`, `radio`)
* move into that folder and execute cmake configuration command with appropriate options
* run make, optionally defining which target(s) to build

Short example for Tranis Plus radio:
```
$ cd opentx
opentx $ mkdir build-taranis-debug && cd $_
opentx/build-taranis-debug $ cmake -DPCB=X9D+ -DGVARS=YES -DLUA=YES -DDEBUG=YES -DCMAKE_BUILD_TYPE=Debug ../
-- The C compiler identification is GNU 4.8.5
-- The CXX compiler identification is GNU 4.8.5
-- Check for working C compiler: /usr/bin/cc
-- Check for working C compiler: /usr/bin/cc -- works
-- Detecting C compiler ABI info
-- Detecting C compiler ABI info - done
-- Check for working CXX compiler: /usr/bin/c++
-- Check for working CXX compiler: /usr/bin/c++ -- works
-- Detecting CXX compiler ABI info
-- Detecting CXX compiler ABI info - done
-- OpenTX 2.2.0
-- Looking for SDL 
-- Looking for include file pthread.h
-- Looking for include file pthread.h - found
-- Looking for pthread_create
-- Looking for pthread_create - not found
-- Looking for pthread_create in pthreads
-- Looking for pthread_create in pthreads - not found
-- Looking for pthread_create in pthread
-- Looking for pthread_create in pthread - found
-- Found Threads: TRUE  
SDL Include Path: /usr/include/SDL
-- The ASM compiler identification is GNU
-- Found assembler: /usr/bin/cc
USING -std=gnu++11
WARNING: can't find gtests source, gtest target will not be available!
-- Looking for QT lupdate 
-- /usr/bin/lupdate
QT lupdate: /usr/bin/lupdate
-- Configuring done
-- Generating done
-- Build files have been written to: opentx/build-taranis-debug
```

Build firmware for the radio:
```
opentx/build-taranis-debug $ make firmware
```

Build Companion and simulator for Tranis Plus:
```
opentx/build-taranis-debug $ make companion22 opentx-taranisplus-simulator
```

Flash the radio with dfu-util (and build firmware if necessary):
```
opentx/build-taranis-debug $ make flash
```

### Hints

To see the actual commands that are executed by make use `VERBOSE=1` parameter with `make` command:
```
opentx/build-taranis-debug $ make firmware VERBOSE=1
```

***

Cmake remembers (caches) all options, therefore this:
```
$ cmake -DPCB=X9D ../
$ cmake -DLUA=YES ../
$ cmake -DLUA=NO ../
```
is equivalent to:
```
cmake -DPCB=X9D -DLUA=NO
```

***
To see all available cmake options use:
```
$ cmake -LH ../
```

***
If you have problems building - try a fresh checkout. compiling 2.1 leaves files that mess 2.2 build.


