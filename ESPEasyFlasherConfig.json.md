# Customizing the Layout of EEF by ESPEasyFlasherConfig.json
```json
{
    "logo": true,
    "devMode": false,
    "serialMonitor" : true,
    "espInfo" : true,
    "baudRate": "460800",
    "readStart": "0x00000", 
    "readSize": "0x400000", 
    "writeStart": "0x00000"
}
```
## Enable/Disable the logo
you can enable/disable the logo by:
```json
"logo": true/false,
```
If you want to use your own logo have a look to the wiki page: [Use your own logo](https://github.com/hredan/ESPEASYFLASHER_2.0/wiki/own-logo).

## Developer Mode
In the Developer Mode you can readout and erase the ESP Flash. You can enable/disable the Mode by:
```json
"devMode": true/false,
"baudRate": "460800",
"readStart": "0x00000", 
"readSize": "0x400000", 
```
For the readout the parameter baudRate, readStart and readSize will be used from the json file. It is not recommended to create an flash image by readout it. Better way [Use the binaries created by Arduino IDE](https://github.com/hredan/ESPEASYFLASHER_2.0/wiki/How-to-get-ESP-binary-files)