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