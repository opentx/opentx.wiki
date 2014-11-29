This page will describe OpenTX source code organization, the system architecture and basic concepts used. This information is intended for future developers to help them get started with contributing to OpenTX. See also [[Github issue workflow]].

The OpenTX github project consist of two sub-projects:
* the radio firmware (runs on radio)
* the Companion (runs on computer)

## Radio firmware

### Source tree organization

Radio firmware is in radio/src directory. It contains various files and directories. Their meaning:
* (root) - various common files, the main() function is in opentx.cpp which also (still) contains much of the core source code.
* /CoOS - configured source of Coocox CoOS RTOS 
* /FatFs - configured source of FatFs (driver for FAT32 file-system)
* /GSC_Mavlink - todo
* /bitmaps - graphics that are included in source
* /bootloader - source for Bootloader (actually most of the source code is taken from existing radio source tree, like drivers)
* /fonts - fonts
* /gui - user interface (menus, views, etc...)
* /lua - configured and patched source of Lua interpreter
* /pulses - drivers for various channel outputs (PPM, DSM2, etc..)
* /targets - HAL layer for various platforms
  * /targets/common_avr - common stuff for AVR platforms (9X, Gruvin9X, etc...)
  * /targets/gruvin9x
  * /targets/mega2560
  * /targets/simu - simulation of actual hardware for stand-alone simulator
  * /targets/sky9x
  * /targets/stock - 9X drivers
  * /targets/taranis - Taranis (all variants) drivers
* /telemetry - telemetry processing code
* /tests - a suite of unit tests based on Google Test framework
* /translations - support for different languages (displayed texts and text to speech algorithms)


There are also various utility programs in radio/util:

radio/wizard source code for new model wizard written in Lua.

RTOS is used on ARM targets (9XR-PRO, Sky9x, Taranis(all versions))

Compiling see 

#### Bootloader/opentx firmware
startup, decision time, load bootloader or main code
limitations

#### Stand-alone simulator

#### Automatic unit testing


### Companion