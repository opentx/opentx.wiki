###Version 2.0.2

* OSX Package available.
* Removed possibility for model name buffer overflow in Wizard
* Fixed accidental mouse wheel scrolling with the mouse over input fields (QT problem)
* Fixed disappearing global variables after Companion edit
* Fixed faulty cross trim display in Companion model edit
* Added all curve types to stock 9X M128
* Fix for curve values corruption in Companion model editor (Only Taranis worked)
* Fixed haptic repeat in custom functions not exported by Companion
* Fixed that the Companion file transfer dialog did not close automatically
* Fixed Default audio volume at zero when creating new Models and Settings file
* Fixed that 6 Position Switch values changed from S21..S26 to !L32 when downloading from Tx
* Fixed EEPROM Backup/Restore problem on 9X128 (variant not used correctly)
* New Taranis start screens added to library
* Fixed that channel limits went up to 150% when extended limits were enabled
* Model edit fix: Offset in Taranis Inputs was missing
* Fixed A3 and A4 V2 value bug in Logical Switches (Companion only)
* Fixed faulty import of inputs when profile were Taranis and EEPROM were 9X
* 
* Cosmetics fixes (Translations, Spelling etc.)


###Version 2.0.1

* Fixed problem where Companion 2 would hang while opening certain 1.52 eepe files.
* Fixed that Sky9x transmitters where not recognized by Companion 2.0.0
* The Wizard can no longer create single servo elevon setups (an impossible setup)
* Correction for timer countdown beep not handled correctly
* Cosmetics fixes (Translations, Spelling etc.)

###Version 2.0.0

* A large number of bugs fixed related to application settings. 
* Model edit dialog rewritten and improved. 
* Model Wizard function added 
* Icon themes introduced. Five themes available. 
* Icons scalable in four different sizes. 
* About dialog rewritten and improved.
* Contributors dialog rewritten and improved. 
* Splash screen editor rewritten and improved. 
* Settings dialog split up in it's logical parts. 
* Writing of eeprom data for other firmware types than OpenTX removed.
* Support introduced for copying firmware to radios with bootloaders. 
* Support for 9XR Pro transmitter. 
* Support for Taranis Plus transmitter. 
* OpenTX terminology updated and corrected. 
* Functionality for burning firmware, reading and writing settings improved and updated. 
* Numerous GUI improvements in all unlisted areas. 
* Finish language support added. 
* Dutch language support added (currently disabled since the contributor gave up before he finished the translation) 
* Introduced consistent functionality for adding and handling radio profiles. A number of bugs corrected in this area. 
* Introduced support for OpenTX 2.0 eeprom format and conversion from earlier formats. 
* Two separate OpenTX simulators combined into one. 
* OpenTX Simulator split off into separate application. 
* Icon support and installation on Linux corrected (it did not work at all on Ubuntu and derivatives) 
* New application icon. 
* Splash screen handling corrected on Linux (the Splash screen would never display). 
* And a lot of other improvements lost in the mist of time... 

###Version 1.52

* Fix crash when writing certain EEPROMS
* Google Earth export of logs containing GPS positions
* DSM2 added for Taranis

###Version 1.51

* Wrong DFU-Util default path (MAC)
* new voices download server (ip address changed to new fiber connection)
* Fixed contributor list


###Version 1.50

* solved issue with taranis radio with some linux distributions
* blank eeprom created using a radio profile that holds calibration data, will contain calibration data from the profile
* new opentx compilation server (ip address changed to new fiber connection)


###Version 1.49

* Stack usage optimizations
* Playsound order is misaligned between companion and the TX
* Model image could not be reset.


###Version 1.48

* Interface fixes
* Hide include dr/expo when not applicable
* Fix extraction of grayscale images from taranis firmwares
* No TX and RX in Taranis telemetry fields
* Issue 255 fixed - "No GVAR selection possible for PLAY VALUE"
* Issue 254 fixed - "SE Language for building opentx"
* Issue 253 fixed - "OpenTX doesn't accept this protocol (DSM2 on Sky9x)"
* Prevent segfault while parsing wrong log files or files with broken lines
* Small bug in model printout
* Fixed wrong display of values in custom functions
* Image in preferences was saved only black & white
* Issue 247 fixed - "Labelled items on radio should not be translated."
* Added support of tstick (taranis like stick) compile option for sky9x opentx firmware


###Version 1.47

* Interface fixes (issues 232,233,238,241)
* Fix for print/compare models
* Function switch parameter on screen different than printout.
* Translations fixes
* Command line print mode
* Better mavlink support
* SE tts language added for taranis
* Alternate font option for opentx added



###Version 1.46

* Interface fixes (issues 224,225)
* Show persistent timers value in modeledit
* Consistent naming of Custom Switches in companion


###Version 1.45

* Various fixes


###Version 1.44

* Fix regression on AND parameter in custom functions
* Add mavlink support for stock and m128 boards


###Version 1.43

* Copy Malfunctions in Custom Functions (Issue 205)
* Enable repeat parameter in functions for all boards
* Remove sink tones from vario for stock/m128 board
* Fix for wrongly named channels in mixerlist (Issue 210)
* Fix badly exported gvars in mixers
* Fix while editing custom switches
* Add access to the release notes of currently selected firmware


###Version 1.42

* Add Companion changelog
* Add Fw release notes browser
* Simplify burn menu for sky9x and Taranis.
* Fix in telemetry conversion (rssi alarm) for stock board
* Drop support of sky9x boards on MacOS due to missing SAM-BA tool.


###Version 1.41

* Fix unneeded rescaling of splash images
* Fix for telemetry screens for Taranis


###Version 1.40

* Log dialog - Split of logging sessions.
* Telemetry screen 1 as default (issue 206)
* Rename all channels in mixer tab accordingly to limits names
* Fix a segfault in phases tabs (Issue 203 regression introduced in release 2140)


###Version 1.39

* Custom functions cut&paste 
* Custom switches cut&paste 
* Color button text in curve editor for MACOSX
* Adjust name lengths for Taranis


###Version 1.38

* Core when model names were > 10 chars


###Version 1.37

* Fix OpenTX segfault in Taranis simulator
* Implement brightness control for Taranis
* Reduce modeledit windows size
* Taranis splash screen in grayscale


###Version 1.36

* Burning windows (with progress bar) now in foreground (Issue 197)
* Allow a selection of tracks for Background Music (Issue 199)


###Version 1.35

* Country names mismatch between Taranis and Companion (Issue 198)
* TIM function in custom switches
* Fix timer switches.
* Taranis LCD adjustment in general settings.
* New tool in curve editor
* Minor fixes
* Expo move bug + invalid chars in channels, expo and mixer names
* Try to reduce modeledit window form MAC
* Wrong init of RF-Module data
* Read flash from TX didn't worked for Taranis
