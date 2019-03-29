A lua script for various sensors.

```lua
-- Some LUA exemples

time = os.date("*t")

commandArray = {}

-- Motion detector
if (devicechanged['deCONZ - Motion Sensor'] == 'On') then
    print("Motion detector detection")
    
    if (otherdevices['working day']== 'On') then
		commandArray['Scene:Morning light']='On'
    else
		if ((time.hour >= 23) or (time.hour < 7)) then
			commandArray['Scene:night light']='On'
		else
			commandArray['Scene:normal light']='On'
		end
		if ((time.hour >= 12) and (time.hour < 20)) then
			commandArray['Scene:Light 2']='On'
		end
	end
end

-- Door openend
if (devicechanged["deCONZ - entry door"] == 'Open') then
    print("Door opened")
    commandArray['Scene:Entrance Light']='On'
end

return commandArray
```