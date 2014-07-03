## General description
These scripts start when called upon by a specific radio function or when the user selects them from a contextual menu. They do their task and are then terminated and unloaded. Please note that all persistent scripts are halted during the execution of one time scripts. They are automatically restarted once the one time script is finished. This is done to provide enough system resources to execute the one time script.

See also:
* [[Lua Model Scripts]] describes continuously running model scripts
* [[Lua Script Reference]] detailed reference of OpenTX Lua implementation and interface
* [[Lua Script Examples]] some example scripts with comments

### Examples of typical use of one-time scripts
* All kind of wizards to setup/edit model settings. The official [model wizard](http://www.open-tx.org/2014/06/02/lua-wizard/) is one example of such script
* Replacement for templates
* Games 

### Limitations of one-time scripts
* When running all other Lua scripts are halted.
* Should not exceed maximum allowed runtime/ number of instructions.

## Anatomy of one-time script

### Location of one-time scripts
Place them anywhere on SD card, the folder `/SCRIPTS/` is recommended. The only exception is official [model wizard](http://www.open-tx.org/2014/06/02/lua-wizard/) script, that should be put into `/SCRIPTS/WIZARD/` folder - that way it will start automatically when new model is created.

### Lifetime of model script
* script is executed when user selects `Execute` on a script file from SD card browser screen.
* script executes until:
  * it returns value different from 0
  * is forcefully closed by user by long press of EXIT key
  * is forcefully closed by system if if it misbehaves (too long runtime, error in code, low memory)


### Script interface definition
Every script must include a **return** statement at the end, that defines its interface to the rest of OpenTX code. This statement defines:
* script **init** function (optional)
* script **run** function

For example:
```lua
-- script body would be here

return { run=run_func, init=init_func }
```
This example defines:
* _run_func()_ function as **periodic execution function** that takes key press event as parameter and returns some value
* _init_func()_ function as function that is **called one time** when script is loaded and begins execution.

Parameter **init** is optional.

### Script initialization
See [script initializaton](https://github.com/opentx/opentx/wiki/Lua-Model-Scripts#script-initialization).


### Script execution
The **run** function is the function that is periodically called for the entire lifetime of script. Syntax of run function is different between [model scripts](https://github.com/opentx/opentx/wiki/Lua-Model-Scripts#script-execution) and one-time scripts.

#### local \<run_function_name\>(event)
```
    Parameters:      event  number that contains currently active key press code. 
                            If no key is pressed the value is 0. 
                            event contains two distinct fields:
                                * what happened (key up, key down, long key press, etc)
                                * which key is/was pressed                             
                            The actual values of event are usually not important inside
                            Lua script, the event is mainly used as one of parameters 
                            for the popupInput() function.

    Return value:    0      script will continue execution (run function will be 
                            called again
                     !=0    script is terminated (ends execution)
```





----
## Example one-time script: Generic Template

This is a template that I made for somebody who wanted to use a switch in order to check the limits of each channel (without any dual rates, expos, offsets etc. applied).

The inserted lines in the mixes are named "A-CAL", which allows the user either to change the switch by calling again the Lua script with another switch, or to remove all inserted lines by selecting "---" as a switch.

![](https://github.com/opentx/opentx/wiki/lua/snapshot_calib1.png)
![](https://github.com/opentx/opentx/wiki/lua/snapshot_calib2.png)

```lua
local swtch = 0

local function init()
  for channel = 0, 32, 1 do
    for idx = 0, model.getMixesCount(channel), 1 do
      mix = model.getMix(channel, idx)
      if mix ~= nil and mix.name == "A-CAL" then
        swtch = mix.switch
      end
    end
  end
end

local function removeTemplate()
  for channel = 0, 32, 1 do
    for idx = 0, model.getMixesCount(channel), 1 do
      mix = model.getMix(channel, idx)
      if mix ~= nil and mix.name == "A-CAL" then
        model.deleteMix(channel, idx)  
      end
    end
  end
end

local function applyTemplate() 
  for channel = 0, 32, 1 do
    count = model.getMixesCount(channel)
    if count > 0 then
      first_mix = model.getMix(channel, 0)
      mix_source = first_mix["source"]
      if mix_source >= 1 and mix_source <= 32 then 
        input = model.getInput(mix_source-1, 0)
        mix = { name="A-CAL", source=input["source"], weight=100, switch=swtch, multiplex=REPLACE }
        model.insertMix(channel, count, mix)
      else
        mix = { name="A-CAL", source=mix_source, weight=100, switch=swtch, multiplex=REPLACE }
        model.insertMix(channel, count, mix)
      end
    end
  end
end

local function run(event)
  lcd.lock()
  result = popupInput("Switch", event, swtch, -SWSRC_LAST, SWSRC_LAST)
  lcd.drawSwitch(62, 24, swtch, 0);
  if result == "OK" then
    removeTemplate()
    if swtch ~= 0 then
      applyTemplate()
    end
    return 1
  elseif result == "CANCEL" then
    return 1
  else
    swtch = result
    return 0
  end
end

return { init=init, run=run }
```
