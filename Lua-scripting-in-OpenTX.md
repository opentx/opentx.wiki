OpenTX 2.0 added support for Lua (current version 5.2.2) user scripts. 

Lua is a lightweight multi-paradigm programming language designed as a scripting language. More at [Wikipedia](http://en.wikipedia.org/wiki/Lua_%28programming_language%29)


There are several types of Lua scripts used in openTX. More general information about Lua scripts can be found on page http://www.open-tx.org/lua-instructions.html

Lua scripts must be placed on SD card in correct folders and have an extension `.lua`. Maximum Lua script file name length is TODO characters.
The script folders have been reorganized in OpenTX 2.0.3. The folder structure looks like this:
* `/SCRIPTS/WIZARD/` - For the Wizard script
* `/SCRIPTS/MIXES/` - For model scripts
* `/SCRIPTS/FUNCTIONS/` - For function scripts
* `/SCRIPTS/«modelname»/telemXX.lua` - For telemetry scripts (planned for 2.0.4) 
* `/SCRIPTS/TEMPLATES/` - For template scripts


Documentation is divided into sub-pages:
* [[Lua Model Scripts]] describes continuously running model scripts
* [[Lua One-time Scripts]] describes one-time running general scripts
* [[Lua Function Scripts]] describes function scripts
* [[Lua Telemetry Scripts]] describes telemetry scripts
* [[Lua Script Reference]] detailed reference of OpenTX Lua implementation and interface
  * [[Lua General Functions]] general purpose functions
  * [[Lua Model Functions]] model manipulation functions
  * [[Lua Display Functions]] LCD display functions
* [[Lua Script Examples]] some example scripts with comments

Links to external documentation:
* [Programming in Lua](http://www.lua.org/pil/contents.html)
* [Lua 5.2 Reference Manual](http://www.lua.org/manual/5.2/manual.html)
