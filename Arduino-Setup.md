```OpenWFOM``` utilizes an [Arduino Mega 2560](https://store.arduino.cc/usa/mega-2560-r3) to handle LED strobing, stim generation, and camera synchronization. 

# Initial Setup

## Programming the Arduino

Start by downloading the [OpenWFOM Arduino Code](https://github.com/ryan-byrne/openwfom/blob/master/openwfom/control/WFOM_COMMUNICATION/WFOM_COMMUNICATION.ino). Open it in the Arduino IDE and [Upload it to the Arduino](https://www.arduino.cc/en/Guide/HomePage)

## Setting the WFOM_ARDUINO System Variable

In order for ```OpenWFOM``` to recognize the Arduino when it is plugged in, you must set the ```WFOM_ARDUINO``` system variable. 

1. Plug your Arduino into an open USB port. 
2. Next, open ```Device Manager``` from the Start Menu and [identify the COM port your Arduino has attached to](https://www.swarthmore.edu/NatSci/echeeve1/Class/E02/Lab01/PortID.html).
3. Open your [System's Environment Variables](https://www.architectryan.com/2018/08/31/how-to-change-environment-variables-on-windows-10/) and create a new variable ```WFOM_ARDUINO```. Set it equal to the COM Port.
4. Confirm you've set the variable by opening up a new Command Prompt and entering:
```
echo %WFOM_ARDUINO%
```
5. The COM Port should then be printed below, i.e.:
```
> echo %WFOM_ARDUINO%
COM4
```

# Wiring the Arduino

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