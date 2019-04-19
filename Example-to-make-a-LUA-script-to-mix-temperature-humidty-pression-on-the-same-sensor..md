Create a virtual device with "Temperature/humidity/barometer" as type.

In this script we are only looking for temperature sensor, because we have the 3 notifications in same time, and baromter is always the last.

```lua
commandArray = {}

function round(value, digits)
    if not value or not digits then
        return nil
    end
        local precision = 10^digits
        return (value >= 0) and
          (math.floor(value * precision + 0.5) / precision) or
          (math.ceil(value * precision - 0.5) / precision)
end

--Mixed sensor for Humidity/Temperature/Pression
if (devicechanged['deCONZ - pression']) then
	print ('Update Mixed sensor')
	--Get all values
	h = otherdevices_humidity['deCONZ - Humidity']..';'..otherdevices_svalues['deCONZ - Humidity']
	t = tostring(round(tonumber(otherdevices_temperature['deCONZ - Temperature']),1))
	p = otherdevices_svalues['deCONZ - pression']
	print('20|0|'..t..';'..h..';'..p)
	--Set new value
	commandArray['UpdateDevice'] = '75|0|'..t..';'..h..';'..p
	
end

return commandArray
```

"75" is the Idx of the created sensor.   
"deCONZ - Humidity" is humidity device.   
"deCONZ - Temperature" is temperature device.   
"deCONZ - Pression" is barometer device.   

I don't know why but otherdevices_barometer['yourdevice'] haven't worked on my Domoticz version.