See also:
* [[Lua Model Functions]] model manipulation functions
* [[Lua Display Functions]] LCD display functions

## General functions

#### getTime()
Returns the time since radio start in multiple of 10ms
```
    Parameters:      none
    Return value:    (number) time time since radio start in multiple of 10ms
```

#### getVersion()
Returns OpenTX version 
```
    Parameters:      none
    Return value:    (number) version (i.e. 2.0)
```
Notice: Lua does not differentiate between integer and float numbers.


#### getValue(source)
Returns the value of a source
```
    Parameters:      source   (number) can be constant (i.e. STICK_RUDDER)
                              (string) or a string name (i.e. “altitude”)
    Return value:    (number) value of source or nil if value is not available
``` 
Supported source constants are:

| name |
|------|
|MIXSRC_FIRST_INPUT|
|MIXSRC_Rud|
|MIXSRC_Ele|
|MIXSRC_Thr|
|MIXSRC_Ail|
|MIXSRC_SA|
|MIXSRC_SB|
|MIXSRC_SC|
|MIXSRC_SD|
|MIXSRC_SE|
|MIXSRC_SF|
|MIXSRC_CH1|
eg getValue(MIXSRC_Ail)

Supported source names are:

| name | value | examle |
|------|-------|--------|
| "altitude" | barometric altitude in meters | 120.56 |
| "altitude-max" | max barometric altitude in meters | 120.56 |
| "vario" | vario speed in m/s | 120.56 |
| "tx-voltage" | Tx voltage in V | 120.56 |
| "rpm" | RPMs | 120.56 |
| "latitude" | GPS latitude in degrees, North is positive | 45.5667 |
| "longitude" | GPS longitude in degrees, East is positive | 120.5677 |
| "pilot-latitude" | first GPS value (usually pilot position) format same as "latitude" |-12.567 |
| "pilot-longitude" | first GPS value (usually pilot position) format same as "longitude" | -0.567 |
Names are case sensitive
eg getValue("altitude")

#### playFile(path)
Plays a file from the SD card
```
    Parameters:      path     (string) full path to wav file (i.e. “/SOUNDS/en/system/tada.wav”)
    Return value:    none
``` 

#### popupInput(title, event, current-value, min, max)
Raises a popup on screen to ask the user a value
```
    Parameters:      title    TODO
    Return value:    (number) value that user selected
``` 