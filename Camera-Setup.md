# System Requirements

Machine Capabilities for ```OpenWFOM```:
* Windows 10 or Linux (headless only)
* 2.68 GHz Quad Core
* 8 GB of RAM
* Hard Drive: 850 MB/s Continuous Write
* PCI Express x8 or greater

The current version was tested using
* [Windows 10, 64-Bit]()
* [AndorSDK 3.14.3]()
* [Andor's Zyla 5.5 sCMOS Camera](https://andor.oxinst.com/products/scmos-camera-series/zyla-5-5-scmos)
* [Bitflow's Karbon CL2-D](https://www.bitflow.com/products/legacy-products/karbon-cl2-d/) - *Discontinued*
* [Spinnaker SDK 2.0.0](https://meta.box.lenovo.com/v/link/view/a1995795ffba47dbbe45771477319cc3)
* [Blackfly S USB3](https://www.flir.com/products/blackfly-s-usb3/)

But should be compatible with:
* Linux or Windows ([in headless mode](https://github.com/ryan-byrne/openwfom/wiki/_new#without-solis))
* [Andor's sCMOS Cameras](https://andor.oxinst.com/products/fast-and-sensitive-scmos-cameras)
* [FLIR's USB3 Cameras](https://www.flir.com/search/?query=usb3&currentMarketId=DEFAULT&currentLanguageCode=en-US)
* [Bitflow's CameraLink Frame Grabbers](https://www.bitflow.com/products/camera-link/).  

# Installing Solis (for Solis Mode)

An installation disk of [Andor Solis](https://andor.oxinst.com/products/solis-software/) comes with any purchase on an Andor sCMOS Camera. If you have misplaced your disk, or never received one, simply reach out to [Andor Support](https://andor.oxinst.com/support/) for a copy.

# Installing the Andor SDK (for Headless Mode)

## On Windows

After downloading the executable, run it to install the necessary drivers and libraries to your system.

### Add AndorSDK to your PATH

In order for the ```OpenWFOM``` to see the drivers and libraries installed by the SDK, the directory ```C:\Program Files\Andor SDK3``` to your path.

If you are unfamiliar how to do so, follow [this guide](https://www.architectryan.com/2018/03/17/add-to-the-path-on-windows-10/).

## On Linux

Installing on Linux is as simple as opening a new ```Terminal```, navigating to where you've downloaded your ```andor-sdk3-VERSION.tar```, and entering:

```
tar -xf andor-sdk3-VERSION.tgz
sudo ./install_andor
```

Replacing VERSION, with the version of the SDK you've downloaded.

# Installing the Spinnaker SDK

Download the [Spinnaker SDK](https://meta.box.lenovo.com/v/link/view/a1995795ffba47dbbe45771477319cc3) executable for your system, and run it.

## Adding PySpin

Once the core Spinnaker SDK drivers have been installed, download the .zip for your system and version of python from the [Spinnaker website](https://meta.box.lenovo.com/v/link/view/a1995795ffba47dbbe45771477319cc3). For example, someone using 64-bit Windows with Python 3.8 should download ```spinnaker_python-2.0.0.146-cp38-cp38-win_amd64.zip```.

Unzip the file, and navigate within its unzipped directory. In your [virtual environment](), run:

```
pip install wheel
pip install spinnaker_python-2.0.0.146-cp38-cp38-win_amd64.whl
```

In the case of 64-Bit Windows and Python 3.8.

# Installing the Frame Grabber

![Karbon1](https://i.imgur.com/0QrAL0u.jpg)

Power down your PC. If you do not have any free x16 PCIe slots, remove whichever components are taking them up.

![Karbon2](https://i.imgur.com/GO3YQDI.jpg)

Install the Frame Grabber into the PCIe slot.

![Karbon3](https://i.imgur.com/30DAaPm.jpg)

Attach both CameraLink cables to the back of the frame grabber with their ends labeled "CAM".

![Karbon4](https://i.imgur.com/GSO62c4.jpg)

Ensure CL-1 and CL-2 are attached to the correct slots, and attach the other ends to the camera.

![Karbon5](https://i.imgur.com/pyj4Sk1.jpg)

 