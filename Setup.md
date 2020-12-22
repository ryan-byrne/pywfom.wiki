## Overview

1. An exposure trigger is sent from the **sCMOS Camera** to the **Arduino**
2. The **Arduino** ([programmed by ```pywfom```]()) then sends a TTL signal to the next **LED Driver**
3. This process repeats for the duration of the acquisition

<p align="center"><img height=400 src="https://github.com/ryan-byrne/pywfom/blob/master/files/pics/wfom_strobe.gif"></p>
<p align="center"><i>Simple animation of WFOM Strobing</i></p>

The **WFOM System** (*Suggested devices are in parenthesis*):
* ***sCMOS Camera*** ([Andor Zyla](https://andor.oxinst.com/products/scmos-camera-series/zyla-4-2-scmos)) - _Captures images of the specimen_
* ***LED Drivers*** ([Thorlabs](https://www.thorlabs.com/newgrouppage9.cfm?objectgroup_id=2616)) - _Strobe at specified wavelengths to capture neural activity and/or hemodynamics_
* ***Mounted LED Array*** ([Thorlabs](https://www.thorlabs.com/newgrouppage9.cfm?objectgroup_id=2692)) - _Strobe at specified wavelengths to capture neural activity and/or hemodynamics_
* ***Arduino*** ([MEGA 2560](https://store.arduino.cc/usa/mega-2560-r3)) - _Controls LED Strobing and stim, as well as triggering additional cameras_

> * (Optional) _**Additional Cameras** ([FLIR Blackfly3](https://www.flir.com/products/blackfly-s-usb3/)) - Capture mouse behaviors_
> * (Optional) _**Additional Data Acquisition** - Use Arduino pins to read data and return through the serial port_
> * (Optional) _**Stepper Motor Stim** - Provide whisker stim using a stepper motor_

## Wiring


