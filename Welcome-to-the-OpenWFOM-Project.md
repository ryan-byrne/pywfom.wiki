**Wide Field Optical Mapping (WFOM)** allows for real-time imaging of the brain in awake, behaving mice, and is a result of the work of the **[Laboratory for Optical Imaging](https://hillmanlab.zuckermaninstitute.columbia.edu/)**, which is part of **Columbia University's [Zuckerman Institute](https://zuckermaninstitute.columbia.edu/)**.

**OpenWFOM** is an attempt to disseminate this technique, as well as its required technology to the Open-Source community.

## Setup

<p align="center"><img align="center" height=400 src="https://hillmanlab.zuckermaninstitute.columbia.edu/sites/default/files/styles/cu_crop/public/private/images/WFOMfigure1.png?itok=0jRAlae7"></p>
<p align="center"><i>Simple diagram of the WFOM Setup</i></p>

The following are main components of the system (with the devices used by LFOI in parentheses):
* **sCMOS Camera** ([Andor Zyla](https://andor.oxinst.com/products/scmos-camera-series/zyla-4-2-scmos)) - _Captures images of the brain_
* **Mounted LED Array** ([Thorlabs](https://www.thorlabs.com/newgrouppage9.cfm?objectgroup_id=2692)) - _Strobe at specified wavelengths to capture neural activity and/or hemodynamics_
* **Arduino** ([MEGA 2560](https://store.arduino.cc/usa/mega-2560-r3)) - _Controls LED Strobing and stim, as well as triggering additional cameras_
* (Optional) **Additional Cameras** ([FLIR Blackfly3](https://www.flir.com/products/blackfly-s-usb3/)) - _Capture additional mouse behaviors_ 

**For a detailed guide of how to set up your WFOM system visit [this page]()**

## Applications

<p align="center"><img align="center" height=300 src="https://hillmanlab.zuckermaninstitute.columbia.edu/sites/default/files/styles/cu_crop/public/content/mouse_brain_sq.jpg?itok=xOQ3QMdn"></p>
<p align="center"><i>Regions seen to flash in resting-state WFOM recordings of neural activity</i></p>

**WFOM** is currently being used on a wide range of studies, including:

* **[Neurovascular coupling](https://hillmanlab.zuckermaninstitute.columbia.edu/content/neurovascular-coupling)**
<p align="center"><img align="center" height=200 src="https://github.com/ryan-byrne/pywfom/blob/master/docs/Legacy/seizure.gif"></p>
<p align="center"><i>Seizure caused by tumor growth imaged using WFOM</i></p>

* **[Resting state activity](https://hillmanlab.zuckermaninstitute.columbia.edu/content/resting-state-dynamics)**

<p align="center"><img align="center" height=200 src="https://github.com/ryan-byrne/pywfom/blob/master/docs/Legacy/neurovascular.gif"></p>
<p align="center"><i>Resting state neural and hemodynamic activity in the awake mouse brain</i></p>

## More Information

For a more in-depth description of WFOM and it's applications, refer to [this paper](https://www.ncbi.nlm.nih.gov/pubmed/27574312)