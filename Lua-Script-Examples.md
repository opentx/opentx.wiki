## Automatic battery cell detection

This **model script** calculates the number of LiPo cells in connected battery and outputs a voltage of one cell. It can be used for automatic setting of low battery alarm in models where different cell count batteries are used interchangeably.

Script algorithm:
* waits for new battery (voltage change from zero to some value)
* calculates number of cells based on battery voltage
* outputs battery voltage divided by number of cells
* when new battery is detected, steps repeat

Script **cellv.lua**:
```lua
-- cell voltage calculator

local inputs = { {"Bat. volt", SOURCE}, {"Play", VALUE, 0, 1, 0} }
local outputs = { "Vcel" }
local wait_end = 0
local cell_count = 1
local state
local filtered_voltage = 0

--state functions forward declaration
local wait, no_battery, wait_to_stabilize, calc, done

function no_battery()
	-- wait for battery
	if filtered_voltage > 3 then
		state = wait_to_stabilize
		wait_end = getTime() + 200
		--print("wait " .. wait_end )
	end
end 

function wait_to_stabilize()
	-- wait some time for battery voltage to stabilize
	if getTime() >= wait_end then
		state = calc
		--print("calc")
	end
end

function calc(play)
	-- calculate cell count
	cell_count = math.ceil(filtered_voltage / 4.25)  --this works up to 12 cells
	print("filtered_voltage: " .. filtered_voltage)
	print("cell count: " .. cell_count)
	-- play detected cell count
	if play > 0 then
		playNumber(cell_count, 0, 0)
		playFile("/SOUNDS/en/celdet.wav") -- wav says: "cell battery detected"
	end
	state = done
	--print("done")
end

function done()
	if filtered_voltage < 2 then
		state = no_battery
		--print("no_battery")
	end
end


local function run(voltage, play)
	filtered_voltage = filtered_voltage * 0.9 +  voltage * 0.1
	--if getTime() % 500 == 0 then print("v: " .. filtered_voltage) end
	if state == nil then state = no_battery end 	--state initialization
	state(play) 	--call state function
	if cell_count > 0 then 
		return (voltage / cell_count) * 102.4 
	end
	return 0
end

return { run=run, input=inputs, output=outputs }
```
Setup screens:

![ff](media/lua/ex1_1.png)

![ff](media/lua/ex1_2.png)

![ff](media/lua/ex1_3.png)

![ff](media/lua/ex1_4.png)

This script must be placed onto SD card into folder `/SCRIPTS/MIXES/`. Script must be activated and its inputs and outputs set in `Model settings` `Custom scripts` page.

This example shows battery voltage (A2) is 11.2 Volts, detected cell count was 3 and calculated voltage for one cell is 3.73 Volts. Script output Vcel is multiplied by 10, so 3.73V is outputted as 37.3.

Vcel output is then used in Logical switch L1, which becomes true when cell voltage drops belov 3.3V (remember value is multiplied by 10).

Special function is added to play battery low warning when L1 is true.

