# Installing the Andor SDK3

## Windows

[Download the executable](https://andor.oxinst.com/products/software-development-kit/software-development-kit) and run it to install the necessary drivers and libraries to your system.

### Add AndorSDK to your PATH

In order for ```pywfom``` to see the drivers and libraries installed by the SDK, the directory ```C:\Program Files\Andor SDK3``` must be added to your ```$PATH``` variable.

If you are unfamiliar how to do this, follow [this guide](https://www.architectryan.com/2018/03/17/add-to-the-path-on-windows-10/).

## Linux

Start by downloading the ```andor-sdk3-VERSION.tar``` file, with ```VERSION``` being your desired version. Open a new ```Terminal```, navigate to where you've saved the ```.tar``` file and run: 

```
tar -xf andor-sdk3-VERSION.tgz
sudo ./install_andor
```

# (Optional) Installing Solis

If instead you would prefer to run ```pywfom``` in ```SOLIS Mode```, you must first install [Solis](https://andor.oxinst.com/products/solis-software/), which comes with any purchase on an Andor sCMOS Camera. If you have misplaced your disk, or never received one, simply reach out to [Andor Support](https://andor.oxinst.com/support/) for a copy.
