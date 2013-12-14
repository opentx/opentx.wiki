# List of openTx Features.

# Features in openTx:

----
**`**` * - New in last firmware

- Calculation **speed optimizations**
- Less Flash, Less RAM used (depending on FW options)

 =Main view=
- **Virtual Switches Screen** for showing Custom Switches CS1-CSC state
- **CH1-8 and CH9-16 values and bars ** screens switchable with LEFT/RIGHT
- One Warning screen for **all switches**
- **LowEEPROM Warning** screens with non blocking transmission
<wiki:comment>
 =General setup=
</wiki:comment>
 =RADIO SETUP=
- **Graphical Sliders** for Speaker and Haptic length
- **Speaker Mode/Length/Strength** separated (compile option)
- **Haptic Mode/Length/Strength** separated (compile option)
- Graphical **ON/OFF Check boxes**
- **Backlight mode** respond on Key press, Stick move or both
- Changing **Stick Mode** without mix mess-up.

 =MODEL SETUP=
 ==MODELSEL==
- Select Model with LONG MENU (not EXIT)
- Copy Model with MENU press
- Move Model with DOUBLE MENU press
- More accurate **Free EEPROM** calculation
- Checking switches, Throttle stick and LowEEPROM on model load.

 ==SETUPmodel== 
- Switching **Lower/Uper case characters in Model Name** with Long LEFT/RIGHT press
- A full featured **Timer2**
- Model based **Throttle warning**
- It's possible to switch  **TX Stick Mode** without messing everything in mixes
- The **throttle trace** in statistics and THt/s/% for Timers can be dependent on Channels and Pots, not only Thr
- THt means trigger: the timer starts at **THR trigger** and doesn't stop when Thr is again at idle
- Model based **Startup Switches warning**
1. On S-Warning press MENU to toggle ON / OFF
1. Place your switches in the default position
1. Press LONG MENU to store them, they will be displayed near the ON / OFF
- Graphical **ON/OFF Check boxes**
- Options not included in compiled FW are displayed in square bracket `[[DSM2](PXX],)`

 ==FLIGHT PHASES== 
- **5 Flight Phases** with Fade In/Out and elective self trims.
- Fade In/Out from 0 to 7.5 seconds
- **Bold FPx** for active Flight Phases
 
 ==DR/EXPO==
- **DR/Expo** with Curve and Flight Phase support
- **Bold weight** for active DR/EXPO
- ***More Flight Phases*** on one DR/EXPO line

 ==MIXER==
- **Inverted curves** in Mixes and Expos
- **Switches like a Mix Sources**
- ***3POS*** source in Mixers and Custom Switches means ID0/1/2 which returns -100% / 0 / +100%
- Simple **Difference for Ailerons**
- **Trims like a slider** - trims can be used as source of mix (**TrmR, TrmE, TrmT, TrmA **)
- Trims in mixes can be selected from OFF, ON, Rud, Ele, Thr, Ail - it's possible to **cross trims between sticks**
- **Fast Inverting values** by pressing +- at same time
- Slow and Delay Up/Down from 0 to 7.5 seconds
- **Bold source** for active mixes
- ***More Flight Phases*** on one mix line
- **`**` * **Extended Weight and Offset** to +/-245

 ==LIMITS==
- **PPM Center Adjustment** in limits (compile option - ppmca)
- **PPM Limit Units** percent or microseconds (compile option - ppmus)
- **Symmetrical** limits (compile option - symlimits)
- **Channel** value **2 Offset** pressing MENU then LONG MENU on Offset
- **Trims 2 Offset**

 ==CURVES==
- 8 curves with **3, 5, 9 or 17 points**
- **Custom Curves** with **custom X** values for each point
- Editable Global Variables that can be used in Mixes and Expos like Weight, Expo and Offset

 ==CUSTOM SWITCHES== 
- TX Battery (**Batt**), **Timers** and **Telemetry** inputs in **Custom Switches**
- Trims can be used as source of custom switch, (**TrmA, TrmT, TrmE, TrmR**) for V1 and V2 values
- **Bold CSx** for active Custom Switches
- **`**` * **Second AND** condition where 012TREAG3456789 corresponds to ID0 ID1 ID2 THR RUD ELE AIL GEA CS3 CS4 CS5 CS6 CS7 CS8 CS9
 
 ==CUSTOM FUNCTIONS== 
- **Safety Channels** (security switches) with ON/OFF switch
- Graphical **ON/OFF Check boxes**
- **Trainer** switches
- **Instant** trim
- **Play sounds** switches
- **Haptic** switches
- **Reset** timers and/or telemetry values
- **Vario** audio alerts
- **Play Track** with voice hardware modification
- **`**` * **Play Both** function where 256/7 means plaing file 256 (switch ON) and 257 (switch OFF) (voice hardware modification)
- **Play Value** of some source (voice hardware modification)
- selectable **Backlight** switch
- **Adjust GV** - Adjust Global Variables with four different type of sources. To change GV parameter source type press LONG MENU
1. Souces (sticks, pots, switches ...)
1. Step +1/-1
1. GV1-GV5
1. Constant (-125 to 125)
- Momentary switches **GEAm** play sound/haptic only once
- Options not included in compiled FW are displayed in square bracket `[[Haptic]], [[Vario]]`
- **Bold switch** for active Function Switches
- **`**` * **Repeat timers** (15/30/60 seconds) for Play Value, Play Both, Play Track
 
 ==TELEMETRY==
- Support for **`FrSky` HUB** 2.0 sensors
- **FAS100** current sensor support
- **Voltage, Current and Consumption** from battery
- for easier set up Range and Offset, **A1/A2** displaying **live value** on telemetry setup screen
- Screen with **Custom Telemetry** view with sensors min/max options
- Screen with **Telemetry Bars**
- **Thresholds** in Telemetry Bars. A1/A2/RSSI threshold is first alarm value, <br>for other telemetry sensors thresholds are set up by Custom Switch and Function Switch combination.
- **Vario acoustic** warnings limits for falling/elevation
- supports **Metric or Imperial units** (compile option)
- **`**` * Telemetry source **Batt** means **TX** battery voltage
- **Cell** and **Cells** telemetry sources are from **RC model** battery (`FrSky` sensors)
- Two custom telemetry **screens** with four Bars or eight Numbers

 ==Other compile options== 
- **Voice** - hardware modification of stock board to play voice tracks
- **Curves** - disable/enable curves in model setup
- **Autoswitch** - in model setup menus automatically set switch by moving some of them
- eeprom **write Progress Bar**
- **Bold** fonts for active FP, DR/Exop, MIX, Custom switches, Function switches in setup menus
- **Nographics** for disabling graphical sliders and ON/OFF checkboxes in setup menus
- **DBLKEYS** - while changing values you can **press two edit keys simultaneously**
1. [= inverted value
1. [LEFT+DOWN](LEFT+RIGHT])  = min value
1. [= max value
1. [UP+DOWN](UP+RIGHT])    = default value
- openTx is prepared for **translations** in several languages (done for en, fr, it, se, cz, de)

**[French Wiki User Guide](https://code.google.com/p/opentx/wiki/OpenTx_Manual_FR)**

**[9xforums Wiki User Guide](http://9xforums.com/wiki/index.php/openTx_user_guide)**

**[English User Guide Download](http://open9x.googlecode.com/files/Open9x%20Manual.pdf)**

**[Czech User Guide Download](https://opentx.googlecode.com/files/OpenTX%20Manual%20CZ.pdf)**

**[German User Guide Download](http://opentx.googlecode.com/files/OpenTx%20Manual%20DE.pdf)**

<table>
  <tr><td>**MAIN SCREEN** views</td><td></td><td></td></tr>
  <tr><td>**Two timers** and **THRt**</td><td>**Statistics** with custom Timers 1 and 2 <br>by press LONG UP on previous screen</td><td>**Delays** <br> press UP on previous screen</td></tr>
</table>
|| https://opentx.googlecode.com/svn/wiki/images3/snapshot_01.png || https://opentx.googlecode.com/svn/wiki/images3/statistic.png ||https://opentx.googlecode.com/svn/wiki/images3/screenshot-1.png || 
|| **HW switches display**<br>and **shaded ID0/1/2 when TRN** || **Custom switches** display<br>pressing LEFT/RIGHT on previous screen || **Telemetry Bars** with **thresholds** <br> press LONG DOWN for Telemetry screens||
|| https://opentx.googlecode.com/svn/wiki/images3/snapshot_02.png || https://opentx.googlecode.com/svn/wiki/images3/snapshot_14.png || https://opentx.googlecode.com/svn/wiki/images3/snapshot_30.png ||
|| **Telemetry** A1/A2, min/max, Cells, RSSI  <br> UP/DOWN to switch telemetry screens || **Telemetry** GPS view HMS or NMEA<br> elective in General Settings  || **Custom Telemetry** view with Timers, <br> min/max values and more ||
|| https://opentx.googlecode.com/svn/wiki/images3/snapshot_19.png || https://opentx.googlecode.com/svn/wiki/images3/snapshot_20.png || https://opentx.googlecode.com/svn/wiki/images3/snapshot_21.png ||
<br>

<table>
  <tr><td>**GENERAL SETTINGS**</td><td></td><td></td></tr>
  <tr><td>**Radio Setup** by press LONG LEFT<br> Speaker, Haptic and other HW settings</td><td>**Gps** settings HMS or NMEA<br> and Time Zone</td><td>**Backlight mode** OFF/Keys/Sticks/Both/ON<br> See also fuction switch "Backlight"</td></tr>
  <tr><td>https://opentx.googlecode.com/svn/wiki/images3/snapshot_26.png</td><td>https://opentx.googlecode.com/svn/wiki/images3/snapshot_29.png</td><td>https://opentx.googlecode.com/svn/wiki/images3/snapshot_71.png</td></tr>
</table>
<br>

<table>
  <tr><td>**MODEL SETTINGS**</td><td></td><td></td></tr>
  <tr><td>**T-Trace** for statistics and THt/s/% source<br>Changing **Up/Low case in model name**<br>by pressing LONG LEFT/RIGHT</td><td>Thr. and Startup **Model based warnings**<br>press LONG MENU on S-Warning<br>to store start-up switches position</td><td></td></tr>
  <tr><td>https://opentx.googlecode.com/svn/wiki/images3/snapshot_32.png</td><td>https://opentx.googlecode.com/svn/wiki/images3/ModelWarnings.png</td><td></td></tr>
  <tr><td>**Flight Phases** <br>with **Bold** active FP1</td><td>**Switch, selectable Trims, Fade**</td><td></td></tr>
  <tr><td>https://opentx.googlecode.com/svn/wiki/images3/snapshot_03.png</td><td>https://opentx.googlecode.com/svn/wiki/images3/snapshot_04.png</td><td></td></tr>
  <tr><td>**DR/EXPO** for Rud/Ele/Thr/Ail<br>Depends on `FlightPhase`, Switch, Side<br>Applied is Weight, Expo, Curve</td><td>**Channel value 2 Offset** (Trim not cleared) <br>press MENU + LONG MENU on Offset</td><td>**Trims 2 Offset** (Trims are cleared)<br>press MENU on **Trims=>Offsets**</td></tr>
  <tr><td>https://opentx.googlecode.com/svn/wiki/images3/DrExpo.png</td><td>https://opentx.googlecode.com/svn/wiki/images3/snapshot_05.png</td><td>https://opentx.googlecode.com/svn/wiki/images3/snapshot_27.png</td></tr>
  <tr><td>**Curves** from 3 to 17 points and<br>**Custom curves** with X and Y values<br>for each point (pt')</td><td>**Custom Switches** with **Timers1/2,<br>Telemetry, PPM** and more sources.<br>**Bold** active CSx</td><td>**Trainer, Trainer per Stick, Play sounds**,<br>Channel **Security** with value,<br>Channel **Instant** value to **Trims**</td></tr>
  <tr><td>https://opentx.googlecode.com/svn/wiki/images3/snapshot_06.png</td><td>https://opentx.googlecode.com/svn/wiki/images3/CustomSwitches_07.png</td><td>https://opentx.googlecode.com/svn/wiki/images3/snapshot_09.png</td></tr>
  <tr><td>**Thr trim** like a **Slider:** in Mix select source <br>TrmR/TrmE/TrmT/TrmA</td><td>**Mix Sources**<br> **Ail** is stick, **AIL** is switch</td><td>**How the FULL was changed**<br>AIL or other HW/SW switch is 0 or 100</td></tr>
  <tr><td>https://opentx.googlecode.com/svn/wiki/images3/snapshot_08.png</td><td>https://opentx.googlecode.com/svn/wiki/images3/MixesSources_12.png</td><td>https://opentx.googlecode.com/svn/wiki/images3/Full-1.png</td></tr>
  <tr><td>**Aileron Diffentiating** 1^st^ ability<br>Differentiated curve from -60 to +100</td><td>**Aileron Diffentiating** 1^st^ ability<br>CH1 with **100% Ail** and **curve1**</td><td>**Aileron Diffentiating** 1^st^ ability<br>CH5 with **-100% Ail** and **inverted curve1**</td></tr>
  <tr><td>https://opentx.googlecode.com/svn/wiki/images3/AilDiff01.png</td><td>https://opentx.googlecode.com/svn/wiki/images3/AilDiff02.png</td><td>https://opentx.googlecode.com/svn/wiki/images3/AilDiff03.png</td></tr>
  <tr><td>**Aileron Diffentiating in MIX** 2^nd^ ability<br>CH1 with **100% Ail** and **40% Differential**</td><td>**Aileron Diffentiating in MIX** 2^nd^ ability<br>CH6 with **100% Ail** and **-40% Differential**</td><td></td></tr>
  <tr><td>https://opentx.googlecode.com/svn/wiki/images3/AilDiff04.png</td><td>https://opentx.googlecode.com/svn/wiki/images3/AilDiff05.png</td><td></td></tr>
</table>

<p align=Center>**TELEMETRY SETUP**</p>

<table>
  <tr><td>**Telemetry** A1/A2 settings <br>first alarm in A1/A2 is **threshold** in bars</td><td>**Telemetry** RSSI and Hub <br>first alarm in RSSI is **threshold** in bars</td><td>**Custom Telemetry** with Timers, <br> **min/max** values and more</td></tr>
  <tr><td>https://opentx.googlecode.com/svn/wiki/images3/snapshot_22.png</td><td>https://opentx.googlecode.com/svn/wiki/images3/snapshot_23.png</td><td>https://opentx.googlecode.com/svn/wiki/images3/snapshot_24.png</td></tr>
  <tr><td>**Telemetry Bars**</td><td>Set Custom Switch threshold <br> for Telemetry Bar (CS4=T1>70°)</td><td>And then set Function SW (CS4)<br>for Telemetry Bar threshold</td></tr>
  <tr><td>https://opentx.googlecode.com/svn/wiki/images3/snapshot_25.png</td><td>https://opentx.googlecode.com/svn/wiki/images3/snapshot_28.png</td><td>https://opentx.googlecode.com/svn/wiki/images3/snapshot_31.png</td></tr>
</table>

<wiki:comment>
|| **What** || **What** || **What** ||
|| https://opentx.googlecode.com/svn/wiki/images3/statistic.png || https://opentx.googlecode.com/svn/wiki/images3/statistic.png || https://opentx.googlecode.com/svn/wiki/images3/statistic.png ||
</wiki:comment>