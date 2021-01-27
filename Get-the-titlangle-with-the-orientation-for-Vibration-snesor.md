This code permit to have both information but using the same widget.   

```lua

commandArray = {}

if (devicechanged['deCONZ - Vibration Sensor2']) then
    print ( '*********** Vibration detector2')
    s = otherdevices_svalues['deCONZ - Vibration Sensor2']
    n = devicechanged['deCONZ - Vibration Sensor2']
    n= devicechanged_ext["nvalue"]
    print ( 'nValue '..tostring(n)..' sValue '..tostring(s) ) 
end

```
