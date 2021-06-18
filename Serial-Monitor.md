# Serial Monitor
![SerialMonitor](https://user-images.githubusercontent.com/48091357/122581496-6464ec80-d057-11eb-83cf-9fc782e17a08.png)
## Enable/Disable Serial Monitor
The Serial Monitor can be enabled or disabled via the ESPEasyFlasherConfig.json.
For enabling you have to use the following setting:
```json
   "serialMonitor" : true,
```
For disabling:
```json
   "serialMonitor" : false,
```

## Start/Stop Serial Monitor
With the On/Off button you can start or stop the Serial Monitor. The received messages from the ESP over the serial connection will be shown in the textbox below the Serial Monitor Control Area. In the screenshot below, you can see the incoming messages of the ESPXXX_jQuery_Mobile_Interface.eef example after ab reset if the ESP microcontroller.
![image](https://user-images.githubusercontent.com/48091357/122603307-6ab59180-d074-11eb-841d-17e2de35f35e.png)

## Hard Resetting of the ESP via RTS pin
If the Serial Monitor is started, you have also the possibility to reset the microcontroller with the button "ESP Reset". This makes sense if you need messages after the reset of the ESP or the microcontroller is in a housing and the reset button on the developer board can not be reached. 