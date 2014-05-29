OpenTX 2.0 added support for Lua (current version 5.2.2) user scripts. 

Lua is a lightweight multi-paradigm programming language designed as a scripting language. More at [Wikipedia](http://en.wikipedia.org/wiki/Lua_%28programming_language%29)


There are two types of Lua scripts used in openTX:
* **Model scripts** - these are run periodically and continuously, similar to mixers
* **One-time scripts** - these run one time when user selects/executes them from the menu

Lua scripts must be placed on SD card in folder `/SCRIPTS` and have an extension `.lua`. Maximum Lua script file name length is TODO characters.

Documentation is divided into sub-pages:
* [[Lua Model Scripts]] describes continuously running model scripts
* [[Lua One-time Scripts]] describes one-time running general scripts
* [[Lua Script Reference]] detailed reference of openTX Lua implementation and interface
  * [[Lua General Functions]] general purpose functions
  * [[Lua Model Functions]] model manipulation functions
  * [[Lua Display Functions]] LCD display functions
* [[Lua Script Examples]] some example scripts with comments

Links to external documentation:
* [Programming in Lua](http://www.lua.org/pil/contents.html)
* [Lua 5.2 Reference Manual](http://www.lua.org/manual/5.2/manual.html)
