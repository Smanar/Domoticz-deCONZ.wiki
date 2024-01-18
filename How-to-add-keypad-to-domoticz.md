Keypad are passives devices, so you need to set first the Deconz Alarm System.
On the deconz frontend (on Domoticz/Custom/Deconz/Tools), set the "Code 0"

![tools_alarm_domoticz](https://user-images.githubusercontent.com/20152487/212544875-d9dee3fb-7512-40e2-9f3b-fccb230e1d2d.png)

Then on the front end again, you need to add the keypad to the alarm system
![alarm_domoticz](https://user-images.githubusercontent.com/20152487/214112368-597e15dc-fb53-4ba2-9536-fde157796f2d.png)

You can access setting with (2), add devices using (3), remove a device with (5) or get the device list in the complete json on (4), on the "devices" part.

![setting_alarm_domoticz](https://user-images.githubusercontent.com/20152487/212544559-e9d15a66-0755-420e-88ce-b7d8ad5680a3.png)

Then on next plugin start you will have a new widget, it happen only if you have set the code0 and add at least one device in the alarm system.

![domoticz_alarm](https://user-images.githubusercontent.com/20152487/212544455-d5bc27e3-0acd-466d-abcb-6911a9c2e48d.png)

If you want to be able to set the alarm state using domoticz, set the "code0" too, on this widget description.
![domoticz_alarm_device](https://user-images.githubusercontent.com/20152487/214060392-7bbf9e39-8490-4a10-bd44-ccdb82c0435d.png)

More information to integrate a Keypad to the Domoticz Alarm System here https://www.domoticz.com/wiki/Alarm_Setup    
