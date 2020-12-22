## Overview

The **WFOM System** (*Suggested devices are in parenthesis*):
> 1. **sCMOS Camera** ([Andor Zyla](https://andor.oxinst.com/products/scmos-camera-series/zyla-4-2-scmos)) - _Captures images of the brain_
> 2. **LED Drivers** ([Thorlabs](https://www.thorlabs.com/newgrouppage9.cfm?objectgroup_id=2616)) - _Strobe at specified wavelengths to capture neural activity and/or hemodynamics_
> 3. **Mounted LED Array** ([Thorlabs](https://www.thorlabs.com/newgrouppage9.cfm?objectgroup_id=2692)) - _Strobe at specified wavelengths to capture neural activity and/or hemodynamics_
> 4. **Arduino** ([MEGA 2560](https://store.arduino.cc/usa/mega-2560-r3)) - _Controls LED Strobing and stim, as well as triggering additional cameras_
> 5. (Optional) **Additional Cameras** ([FLIR Blackfly3](https://www.flir.com/products/blackfly-s-usb3/)) - _Capture mouse behaviors_
> 6. (Optional) **Additional Data Acquisition**  - _Use the analog ports of the Arduino to read data through it's serial port_
> 7. (Optional) **Stepper Motor Stim** ([]()) - 

**WFOM** works by the **sCMOS Camera** triggering an array of LEDs set to different wavelengths
> 1. **sCMOS exposure** trigger sent to **Arduino**
> 2. **Arduino** sends strobes to next LED Driver (determined by ```pywfom```)
> 3. **LED** remains on until next **exposure trigger**

<p align="center"><img height=400 src="https://github.com/ryan-byrne/pywfom/blob/master/files/wfom_strobe.gif"></p>
<p align="center"><i>Simple animation of the WFOM Strobing</i></p>