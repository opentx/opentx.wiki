use cases/examples
limitations
program flow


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
