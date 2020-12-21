## Overview

* **WFOM** works by a **sCMOS Camera** triggering an array of LEDs set to different wavelengths
> 1. The **sCMOS trigger signal** is sent to an **[Arduino]()**
> 2. Which in turn sends its own **TTL signal** to a specified **LED Driver** (determined by ```pywfom```)

<p align="center"><img align="center" height=400 src="https://hillmanlab.zuckermaninstitute.columbia.edu/sites/default/files/styles/cu_crop/public/private/images/WFOMfigure1.png?itok=0jRAlae7"></p>
<p align="center"><i>Simple diagram of the WFOM Setup</i></p>

The following are main components of the system (with the devices used by LFOI in parentheses):
1. **sCMOS Camera** ([Andor Zyla](https://andor.oxinst.com/products/scmos-camera-series/zyla-4-2-scmos)) - _Captures images of the brain_
2. **Mounted LED Array** ([Thorlabs](https://www.thorlabs.com/newgrouppage9.cfm?objectgroup_id=2692)) - _Strobe at specified wavelengths to capture neural activity and/or hemodynamics_
3. **Arduino** ([MEGA 2560](https://store.arduino.cc/usa/mega-2560-r3)) - _Controls LED Strobing and stim, as well as triggering additional cameras_
* (Optional) **Additional Cameras** ([FLIR Blackfly3](https://www.flir.com/products/blackfly-s-usb3/)) - _Capture additional mouse behaviors_ 

## 