## WARNING

###Do not use Lua model scripts for controlling any aspect of your model that could cause a crash if script stops executing.

## General description
Each model can have several model scripts associated with it. These scripts are run periodically for entire time that model is selected/active. These scripts behave similar to standard OpenTX mixers but at the same time provide much more flexible and powerful tool.

Typically model scripts take several values as inputs, do some calculation or logic processing based on them and output one or more values. Each run of scripts should be as short as possible. Exceeding certain script execution runtime will result in script being forcefully stopped and disabled.

See also:
* [[Lua One-time Scripts]] describes one-time running general scripts
* [[Lua Script Reference]] detailed reference of OpenTX Lua implementation and interface
* [[Lua Script Examples]] some example scripts with comments


### Examples of typical use of model scripts
* replacement for complex mixes that are **not critical to model function**
* complex processing of inputs and reaction to their current state and/or their history
* filtering of telemetry values
* automatic detection of number of battery cells and setting of low battery threshold
* automatic announcing of maximum altitude for each DLG throw
* see also [[Lua Script Examples]]


### Limitations of model scripts
* Should not display anything on LCD screen.
* Can't wait for user input via dialog.
* Should not exceed maximum allowed runtime/ number of instructions.
* Standard OpenTX mixes are run every XX milliseconds in a very deterministic way (guaranteed execution) while model scripts are run from another thread with less priority. Their execution period is around 30ms and is not guaranteed! 
* A script could be disabled/killed anytime due to several causes like (error in script, not enough free memory, etc...)



## Anatomy of model script

### Location of model scripts
Place them on SD card in folder `/SCRIPTS/MIXES/`

### Lifetime of model script
* script is loaded from SD card when model is selected
* script **init** function is called
* script **run** function is periodically called (inside GUI thread, period cca 30ms)
* script is stopped and disabled if it misbehaves (too long runtime, error in code, low memory)
* all model scripts are stopped while one-time script is running (see [[Lua One-time scripts]])

### Script interface definition
Every script must include a **return** statement at the end, that defines its interface to the rest of OpenTX code. This statement defines:
* script **inputs** (optional)
* script **outputs** (optional)
* script **init** function (optional)
* script **run** function

For example:
```lua
-- script body would be here

return { input=inputs, output=outputs, run=run_func, init=init_func }
```
This example defines:
* _inputs_ table (array) as **input** values to model script
* _outputs_ table as **output** of model script
* _run_func()_ function as **periodic execution function** that takes inputs as parameters and returns outputs table
* _init_func()_ function as function that is **called one time** when script is loaded and begins execution.

Parameters **init**, **input** and **output** are optional. If model script doesn't use them, they can be omitted from return statement. Example without **init** and **output**:
```lua
local inputs = { { "Aileron", SOURCE }, { "Ail. ratio", VALUE, -100, 100, 0 } }

local function run_func(ail, ratio)
    -- do some stuff
    if (ail > 50) and ( ratio < 40) then
        playFile("foo.wav")    
    end
end

-- script that only uses input and run
return { run=run_func, input=inputs }
```



### Script initialization
If defined, **init** function is called right after the script is loaded from SD card and begins execution. Init is called **only once** before the run function is called for the first time.

#### local \<init_function_name\>() 
called once before first call to run function
```
    Parameters:      none
    Return value:    none
```

### Script execution
The **run** function is the function that is periodically called for the entire lifetime of script. Syntax of run function is different between model scripts and [[one-time scripts|Lua One-time Scripts]].

#### local \<run_function_name\>([first input, [second input], ...])
```
    Parameters:      <>     zero or more input values, their names are arbitrary,
                            their meaning and order is defined by the input table
    Return value:    none   if output table is empty (i.e. script has no output)
                     values (comma separated list of values) list of output values, 
                            their order and meaning is defined by the output table
```



## Example model script: Delta mixer

This example shows how to setup a single delta mix, with its configuration pages (2 sources with a weight on each). It should not be used for real model!  This example has four inputs and two outputs:
```lua
-- this is comment in LUA

-- inputs definition, here we use variable named inp. 
-- 
local inp = {
             -- first input: user defined input that will be 
             -- displayed as "Aileron" in setup screen
              { "Aileron", SOURCE },     
              { "Elevator", SOURCE },
            -- third input: user defined constant value 
              { "Ail. ratio", VALUE, -100, 100, 0 },
              { "Ele. ratio", VALUE, -100, 100, 0 }
            }

-- outputs definition
local out = { "Elv1", "Elv2" }

-- periodic run function
-- order of parameters follows inp definition,
-- first parameter is "Aileron", second is "Elevator", etc...
local function run_func(input1, input2, ratio1, ratio2) 
  -- remember to use local modifier for variables, 
  -- if omitted variable value1 would be GLOBAL!

  -- input1 has current value of input that is selected 
  -- under "Aileron" in script setup screen
  local value1 = (input1 * ratio1) / 100
  local value2 = (input2 * ratio2) / 100
  -- again, REMEMBER local
  local elevon1 = value1 + value2
  local elevon2 = value1 - value2

  -- now return outputs
  -- elevon1 returned for "Elv1", elevon2 for "Elv2"
  return elevon1, elevon2  
end

-- declaration of interface (we do not use init in this example)
-- this is where we link our local variables and funcitons to the OpenTX
-- run_func() is defined as run function
-- inp table is defined as input
-- out table is defined as output
return { run=run_func, input=inp, output=out}
```

This is how a configuration screen looks for above script:

![vtail example](https://github.com/opentx/opentx/wiki/lua/snapshot_delta.png)


See also:
* [Inputs syntax](Lua-Script-Reference#inputs-syntax)
* [Outputs syntax](Lua-Script-Reference#outputs-syntax)
