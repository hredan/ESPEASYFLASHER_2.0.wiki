# Welcome to the ESPEASYFLASHER_2.0 wiki!
![EEF_CrossSoftware_3000ms](https://user-images.githubusercontent.com/48091357/123086748-1881c100-d424-11eb-9189-bef6e9a8bbd9.gif)
## What is the ESPEasyFlasher_2.0 (EEF)
The EEF is a simple cross software GUI for the [esptool](https://github.com/espressif/esptool) to flash ESP8266 & ESP32 microcontroller from Espressif. The EEF itself is also implemented in python like the esptool and is using tkinter as GUI framework. Tkinter is a standard library of python, so if you want using the ESPEasyFlasher_2.0 you have only install the [python package esptool](https://pypi.org/project/esptool/) with:
```batch    
pip install –upgrade esptool
```
After the installation of the package you can start the ESPEasyFlasher in python with the following command:
```batch    
python ESPEasyFlasher.py
```
or
```batch    
python3 ESPEasyFlasher.py
```
If you have to use python or python3 depends on your python installation. With the command:
```batch    
python --version
```
you can check the python version, ESPEasyFlasher required Python 3.
## Features of EEF
* EEF is a cross-platform software, because it is implemented as python script
* [Customization without source code changes over ESPEasyFlasherConfig.json](https://github.com/hredan/ESPEASYFLASHER_2.0/wiki/Customization-of-EEF)
* [Using your own logo to share your ESP ideas](https://github.com/hredan/ESPEASYFLASHER_2.0/wiki/own-logo) 
* [easy configuration of esptool parameter by eef files](https://github.com/hredan/ESPEASYFLASHER_2.0/wiki/EEF-files)
* [Integrated Serial Monitor](https://github.com/hredan/ESPEASYFLASHER_2.0/wiki/Serial-Monitor)
* [Reset via RTS pins](https://github.com/hredan/ESPEASYFLASHER_2.0/wiki/Serial-Monitor#hard-resetting-of-the-esp-via-rts-pin)
* [EEF Releases contains executable binaries for different platforms as examples](https://github.com/hredan/ESPEASYFLASHER_2.0/wiki/Executable-example-for-different-os-systems,-try-it!), created with pyinstaller. You can take this examples with you own ESP binaries, customizing it, and share it with your Customers/Followers.

## Try it!
It is very simple, what you need is an ESP8266 or ESP32. [Download the zip file for you specific platform](https://github.com/hredan/ESPEASYFLASHER_2.0/releases/latest). Unzip the file an start the executable. For more details have a look to the wiki page [Executable example](https://github.com/hredan/ESPEASYFLASHER_2.0/wiki/Executable-example-for-different-os-systems,-try-it!)
The zip files contains 2 examples for an ESP8266 and the same 2 example for an ESP32
1. Blinking LED on ESP board
1. jQuery Web Interface to switch on/off the LED on the ESP board