# Arduino

This page is meant to provide more information on wiring and programming the Arduino for the ```OpenWFOM``` imaging system.

## Installing the Required Code

Start by navigating to the [OpenWFOM Arduino Code](https://github.com/ryan-byrne/openwfom/blob/master/openwfom/resources/arduino/WFOM_LED_communications_2/WFOM_LED_communications_2.ino). Copy and Paste it into your Arduino IDE and [Upload it to the Arduino](https://www.arduino.cc/en/Guide/HomePage)

## Wiring the Arduino

Refer the the diagram for wiring.

# Software

To install the required software for OpenWFOM, see the README on [OpenWFOM's repository page](https://www.github.com/ryan-byrne/wfom).

```
openwfom/
|
|-- __init__.py   <-- Blank File (For Packaging)
|-- wfom.py       <-- Main WFOM Module
|-- command_line.py <-- Adds scripts to PATH
|
|-- JavaGUI/
|   |-- JARs/
|   |   |-- *.jar <-- GUI JARs
|   |   
|-- resources/
|   |-- arduino/
|   |   |-- *.ino <-- Arduino Code
|   |-- asciiart/
|   |   |-- *.txt <-- ASCII Mouse Drawings
|   |-- solis_scripts/
|   |   |-- *.pgm <-- Andor Basic Scripts
|
```