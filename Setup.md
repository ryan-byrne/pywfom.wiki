# Computer

## Minimum Requirements

* Windows 10
* 2.68 GHz Quad Core
* 8 GB of RAM
* Hard Drive: 850 MB/s Continuous Write
* PCI Express x8 or greater

## Setup

For OpenWFOM to operate at a framerate of 100 fps, 

### Drivers

### Connections

# Camera

The camera used on the OpenWFOM system is an [Andor Zyla sCMOS](https://andor.oxinst.com/products/scmos-camera-series/zyla-4-2-scmos), with sCMOS standing for Complementary Metal-Oxide Semiconductor.

![Image of an Andor Zyla cMOS](https://andor.oxinst.com/assets/components/phpthumbof/cache/97250eb3150271782826176776610498591.c6c195de2b159dd0d16c4550e9629a70.png)

Camera Capabilities
* 100 Full Frame fps via [CameraLink](https://andor.oxinst.com/assets/uploads/andor-support-resources/FAQ028.pdf)
* 4.2 Mp Resolution
* 82% [Quantum Efficiency](https://www.photometrics.com/learn/imaging-topics/quantum-efficiency)

## Camera Setup

### Assembly

### Link to Computer

# LEDs

## Setup

### LED Lens Assembly

### Attaching to Drivers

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