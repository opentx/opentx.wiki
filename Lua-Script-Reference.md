* [[Lua General Functions]] general purpose functions  
* [[Lua Model Functions]] model manipulation functions
* [[Lua Display Functions]] LCD display functions

## General syntax

### Local vs. global
All Lua model scripts in OpenTX exist in same Lua environment. This means, that they share global functions and variables. Using global variable with the same name from two different scripts could lead to unpredictable results. Therefore the use of global variables and functions should be avoided!

TODO: how to share data between scripts

#### Warning
Even variables defined inside local functions without **local** keyword are global. For example if we have two scripts, script1:
```lua
local function run()
    global_var = 7   -- this one is GLOBAL
    local local_var = "foo"   -- this one is local to script1, 
                              -- but visible in all script1 functions
end
```
and script2:
```lua
local function run()
    if global_var == 7 then   -- here global_var is already defined from script1
        playFile("Whoopsie.wav")
    end
    if local_var == "foo" then   -- local_var here is nil, because it was not yet assigned
        print("We don't get here, local_var is nil")
    end
end
```
If we execute both scripts, we would hear "Whoopsie.wav" (if it is present on SD card). This means that variable **global_var** is actually global even if it is first defined in some local function in other script. 


###Local variables
Script can have any number (limited by memory usage) of local variables, their value is preserved between each call to run function. They are defined as:
```lua
local simple_number = 4
local some_table = {1, 2, 120}
```
Local variables are only visible to the script that defined them. Two scripts can define a local variable with the same name. These two variables don't share anything, each script has his own instance of variable.


### Local functions
Script can have any number (limited by memory usage) of local functions:
```lua
local function some_function(a, b, c)
    local value1 = a + b * c
    return value1
end
```
Local functions are only visible to the script that defined them. Two scripts can define a local function with the same name. These two functions don't share anything, each script has his own instance of function.



### Inputs syntax
Input are only used in [model scripts](Lua Model Scripts). However same number format is returned by function _getValue()_.

#### Number format
Inputs are analogue values from opentTX that converted to 16 bit signed integers before they reach Lua script.

Analogue values such as sticks and sliders have value in precent **multiplied by 10.24**:

| aileron stick value |  input value to script |
|----------------------:|------------------------:|
| 0% | 0 |
| 60.6% | 620 |
| 100.0% | 1024 |
| -100.0% | -1024 |

Switches (real and logical) are represented as:

| switch position |  input value to script |
|----------------------|------------------------:|
| down (-100%)  |  -1024 |
| middle | 0  |
| up (100%) | 1024 |

Telemetry values are returned as proper values:

| telemetry value |  input value to script |
|----------------------|------------------------:|
| altitude 120.5m  |  120.5 |
| A1 voltage 5.47V |  5.47  |
| consumption 1260mAh | 1260 |


#### Types of inputs
There are two kinds of inputs:
* SOURCE 
* VALUE

#### SOURCE 
Source type provides current value of selected OpenTX variable (stick position, slider, channel). User assigns  assigns actual source for this input in Custom script menu. Source can be any value OpenTX knows about (inputs, channels, telemetry values, switches, custom functions,...).

Syntax: `{ name, SOURCE }`    
Example: `{ "Aileron", SOURCE }`

Defines SOURCE type input with name **Aileron**. Name length is limited to TODO.

#### VALUE
Value type provides constant value that user sets in Custom script menu

Syntax: `{ name, VALUE, min, max, default }`    
Example: `{ "Ratio", VALUE, -100, 100, 0 }`

Defines VALUE input with name **Ratio** that has limits -100 and 100 and default value of 0. Name length is limited to TODO. 

### Outputs syntax
Outputs are only used in model scripts.

Syntax: `{ name1, name2 }`    
Example: `{ "Calc", "Out" }`

Output name is limited to four characters.

#### Number format
Outputs are 16 bit signed integers when they leave Lua script and are then **divided by 10.24** to produce output value in percent:

| output from script |  output as seen from OpenTX |
|----------------------:|------------------------:|
| 0  |  0% |
| 996 | 97.2% |
| 1024 | 100% |
| -1256 | -122.7% |


