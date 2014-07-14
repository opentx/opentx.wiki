## General description
These scripts are used for building customized telemetry screens. Theoretically it is possible to have up to 7 custom telemetry screens, all written in Lua. It is possible to use different scripts on a per model basis.

## Anatomy of telemetry script

### Location of telemetry scripts
Place them on SD card in the folder `/SCRIPTS/«modelname»/telemX.lua` where X is a number from 0 to 6. 

Example: `/SCRIPTS/Extra/telem0.lua` would be first custom telemetry screen for model `Extra`.


### Lifetime of telemetry script
* script is loaded from SD card and executed when the model is loaded.
* script **init** function is called
* if defined script **background** function is periodically called when custom telemetry screen **is not visible**
* script **run** function is periodically called when custom telemetry screen **is visible**
* script is stopped and disabled if it misbehaves (too long runtime, error in code, low memory)
* all telemetry scripts are stopped while one-time script is running (see [[Lua One-time scripts]])


### Script interface definition
Every script must include a **return** statement at the end, that defines its interface to the rest of OpenTX code. This statement defines:
* script **init** function (optional)
* script **background** function (optional from OpenTX 2.0.6)
* script **run** function

For example:
```lua
-- script body would be here

return { run=run_func, init=init_func, background=bckgrnd_func }
```
This example defines:
* _bckgrnd_func()_ function as **periodic execution function** that is periodically called when custom telemetry screen **is not visible**
* _run_func()_ function as **periodic execution function** that is periodically called when custom telemetry screen **is visible**
* _init_func()_ function as function that is **called one time** when script is loaded and begins execution.

Parameter **init** is optional.

### Script initialization
See [script initializaton](https://github.com/opentx/opentx/wiki/Lua-Model-Scripts#script-initialization).


### Script execution
The **run** or **background** function is the function that is periodically called for the entire lifetime of script. Which one is called depends on the visibility of custom telemetry screen:
* not visible - the **background** function is called. Script should not draw to screen. Usually used to store/process telemetry data.
* visible - **run** function is called. Script should draw its screen.

#### local \<background_function_name\>()
```
    Parameters:      none                          
    Return value:    none
```

#### local \<run_function_name\>(event)
```
    Parameters:      event  number that contains currently active key press code. 
                            If no key is pressed the value is 0. 
                            event contains two distinct fields:
                                * what happened (key up, key down, long key press, etc)
                                * which key is/was pressed                             
    Return value:    none
```

## Example telemetry script
See [Lua Telemetry Screen #1](http://www.open-tx.org/2014/06/27/telem1-lua/)

