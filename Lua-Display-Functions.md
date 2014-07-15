See also:
* [[Lua General Functions]] general purpose functions  
* [[Lua Model Functions]] model manipulation functions

## Display functions

#### lcd.lock()
Prevents main OpenTX code from modifying LCD screen. This lock is reset every time script is run and must be set again if script wants LCD to be locked one more iteration.
```
    Parameters:      none
    Return value:    none
``` 


#### lcd.clear()
Clears LCD screen
```
    Parameters:      none
    Return value:    none
``` 


#### lcd.getLastPos()
Returns x position of last drawn text
```
    Parameters:      none
    Return value:    x postion
``` 


#### lcd.drawPoint(x, y)
Draws a single pixel at (x,y) position
```
    Parameters:      x        (number) x position in pixels 
                     y        (number) y position in pixels 
    Return value:    none
```
Notice: Taranis has LCD display width of 212 pixels and height of 64 pixels. Position (0,0) is at top left. Y axis is negative, top line iz 0, botom line is 63.

#### lcd.drawLine(x1, y1, x2, y2)
Draws a line from (x1,y1) to (x2,y2)
```
    Parameters:      <four>   (numbers) same as lcd.drawPoint()
    Return value:    none
```

#### lcd.drawRectangle(x, y, width, height)
Draws a rectangle from top left corner (x,y) of specified width and height
```
    Parameters:      <x,y>    (numbers) top left corner position, same as lcd.drawPoint()
                     width    (number) width in pixels
                     height   (number) height in pixels
    Return value:    none
```

#### lcd.drawFilledRectangle(x, y, width, height, flags)
Draws a filled rectangle from top left corner (x,y) of specified width and height and style
```
    Parameters:      <x,y>    (numbers) top left corner position, same as lcd.drawPoint()
                     width    (number) width in pixels
                     height   (number) height in pixels
                     flags    (number) rectangle style:
                                 0 -     square corners
                                 ROUND - rounded corners
    Return value:    none
```


#### lcd.drawGauge(x, y, width, height, value, max)
Draws a horisontal gauge (bar) from top left corner (x,y) of specified width and height
```
    Parameters:      <x,y>    (numbers) top left corner position, same as lcd.drawPoint()
                     width    (number) width in pixels
                     height   (number) height in pixels
                     value    (number) value to display
                     max      (number) maximum value (this represents 100% or full bar)
    Return value:    none
```


#### lcd.drawText(x, y, text, flags)
Draws a text beginning at (x,y)
```
    Parameters:      <x,y>    (numbers) top left text position, same as lcd.drawPoint()
                     text     (string) text to display
                     flags    (number) defines display style
    Return value:    none

    flags values:    0        normal font
                     XXLSIZE  extra large font
                     DBLSIZE  dobule size font
                     MIDSIZE  mid size font
                     SMLSIZE  small font
                     INVERS   inverted display
                     BLINK    blinking text

    All flags values can be combined together using "+" operator 
    although DBLSIZE, MIDSIZE and SMLSIZE kind of contradict them self
```
Notice: 
* TODO codes for special characters

#### lcd.drawTimer(x, y, time, flags)
Draws a timer at (x,y)
```
    Parameters:      <x,y>    (numbers) top left text position, same as lcd.drawPoint()
                     time     (number) timer value in seconds
                     flags    (number) display style:
                                 0 normal style
                                 DBLSIZE  big font 
                                 MIDSIZE  medium font
    Return value:    none
```

#### lcd.drawNumber(x, y, value, flags)
Draws a number at (x,y)
```
    Parameters:      <x,y>    (numbers) top left text position, same as lcd.drawPoint()
                     value    (number) timer value in seconds
                     flags    (number) in addition to flags from lcd.drawText() 
                                 PREC1    divide number by 10 and display with one decimal place
                                 PREC2    divide number by 100 and display with two decimal places
                                 LEFT     left aligned (default is right alignment)
    Return value:    none
```

#### lcd.drawChannel(x, y, field, flags)
Draws current value and unit for specified telemetry filed  at (x,y)
```
    Parameters:      <x,y>    (numbers) top left text position, same as lcd.drawPoint()
                     field    (number or string) defines which telemetry field is displayed:
                                 <number>  field defined by its field id number
                                 <string>  field defined by its name 
                     flags    (number) flags from lcd.drawText() 

    Return value:    none

    field values:   TODO mapping between field number and telemetry sources
```


#### lcd.drawSwitch(x, y, switch, flags)
Draws a text representation of switch at (x,y)
```
    Parameters:      <x,y>    (numbers) top left text position, same as lcd.drawPoint()
                     switch   (number) number of switch to display, negative number
                              displays negated switch 
                     flags    (number) in addition to flags from lcd.drawText() 
    Return value:    none

    switch values:   TODO mapping between switch number 
```

#### lcd.drawSource(x, y, source, flags)
Draws text representation of specified mixer source at (x,y)
```
    Parameters:      <x,y>    (numbers) top left text position, same as lcd.drawPoint()
                     source   (number) defines which source is displayed
                     flags    (number) flags from lcd.drawText() 

    Return value:    none

    switch values:   TODO mapping between source number 
```


#### lcd.drawPixmap(x, y, path)
Draws a bitmap at (x,y)
```
    Parameters:      <x,y>    (numbers) top left bitmap position, same as lcd.drawPoint()
                     path     (string) full path to the bitmap on SD card (i.e. “/BMP/test.bmp”)
    Return value:    none
```


#### lcd.drawScreenTitle(title, idx, cnt)
Draws a title bar 
```
    Parameters:      title    (string) text for the title
                     idx      (number) page number
                     cnt      (number) total number of pages. Only used as indicator 
                              on the right side of title bar (i.e. idx=2, cnt=5, display "2/5")

    Return value:    none
```

