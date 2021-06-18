# Welcome to the ESPEASYFLASHER_2.0 wiki!

## What is the ESPEasyFlasher_2.0 (EEF)
The EEF is a simple GUI for the [esptool](https://github.com/espressif/esptool) to flash ESP8266 & ESP32 microcontroller from Espressif. The EEF itself is also implemented in python like the esptool and is using tkinter as GUI framework. Tkinter is a standard library of python, so if you want using the ESPEasyFlasher_2.0 you have only install the [python package esptool](https://pypi.org/project/esptool/) with:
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
