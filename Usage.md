# Using OpenWFOM

As outlined in the README on the [OpenWFOM repository](https://github.com/ryan-byrne/wfom), there are two ways to run the ```openwfom``` script, via Python Package or command line. ***In this example, we will be using the command line tool.***

To begin an acquisition, simply run the script from CMD:

```
wfom-run
```

***Note:*** Because the default options were used, the script will run with **command line prints** and **ERROR prompts**. For more on OpenWFOM's command line options, refer to [the README.](https://github.com/ryan-byrne/wfom/blob/master/README.md#command-line-arguments)

# The GUI's

While ```wfom-run``` executes on the computer, the user will be prompted with a series of **five** GUIs, which have each been written in Java, have been complied into executable JARs. They set the values of the ```settings.json``` file, update the ```archive.json``` file, as well as perform a variety of other functions.

Before diving too far into the GUI's, the ```settings.json``` and ```archive.json``` files should be discussed a bit further.

## JSON

First, [JSON](https://www.json.org/json-en.html) is a lightweight data interchange format. It is also language independent. Because OpenWFOM utilizes both Java and Python, this makes JSON ideal for storing the camera settings, timestamps, etc. of our WFOM acquistions.

It also allows for a variety of data structures (i.e. objects, arrays, strings), each of which must be stored during the execution of ```wfom-run```.

An example of how a JSON file would store information, in this case the *uni, mouse, and timestamp* from the output of the ```info.jar``` is shown below.

``` json
{
  "info": {
    "uni": "",
    "mouse": "cm102",
    "timestamp": "22-04-2020 16:49:53"
  },
  "status": 2
}
```

## Settings

The main acquisition function ```openwfom.wfom.run()``` works by checking the ```settings.json``` file for any missing settings (i.e. camera, info, etc) then opening the corresponding GUI for those settings. Once each section has been completed, the acquisition will begin.

A completed ```settings.json``` file is shown below.

``` JSON
{
  "stim": {
    "stim_length": "4.00",
    "pre_stim": "6.00",
    "num_of_stims": "5",
    "post_stim": "12.00"
  },
  "strobe_order": ["Green", "Blue", "Red"],
  "run": {
    "num_run": "5",
    "run_len": "110.0"
  },
  "camera": {
    "exposure": "0.5",
    "bottom": "1",
    "framerate": "9.09911",
    "width": "2048",
    "length": "1",
    "binning": "1",
    "height": "2048"
  },
  "info": {
    "uni": "rjb2202",
    "mouse": "cm103",
    "timestamp": "06-05-2020 10:47:01"
  }
}
```

## Archive

The second JSON file used by OpenWFOM is ```archive.json```, which stores:
* Settings that have been previously saved.
* Mice that have previously been used and how many times.

## Info GUI

Opened when the ```info.jar``` file is executed.

![Info GUI](https://imgur.com/dSuRcU4.png)

The **Info GUI** creates the ```settings.json``` file and populates it with:
* The UNI (or User ID of the person conducting the test)
* The mouse number
* A timestamp of when the test was begun

***NOTE:*** The **Info GUI** can also fully populate the ```settings.json``` file if ```Use Existing Settings``` is selected.

If the mouse number has been used before, it updates ```archive.json``` to increase the number of runs the mouse has been used for.

If there is no ```archive.json``` file, an empty one is created.

## Camera GUI

Opened when the ```camera.jar``` file is executed.

![Camera GUI](https://imgur.com/JHiVaWR.png)

The Camera GUI is where the Zyla Settings are determined. Before the settings can be deployed, they must first be previewed in SOLIS.

Selecting the **Preview** button sends the settings to a ```settings.txt``` file. A Python script is watching this file for changes, and when any are made, they are deployed to the camera via the ```set_parameters.pgm``` script, which is automatically executed within SOLIS via the [pywinauto](https://pypi.org/project/pywinauto/) Python Package.

Once the preview has begun, the **Continue** button will be enabled, and the settings can be sent to ```settings.json```.

## Strobe GUI

Opened when the ```strobe.jar``` file is executed.

![Strobe GUI](https://imgur.com/JeFiL8Z.png)

This GUI is meant to determine the ```strobe_order``` section of the ```settings.json``` file.

The GUI has two modes **Test LEDs** and **Set Order**.

### Test LEDs

This mode should be set when the user needs to check and/or adjust the brightness of the colored LEDs. When this mode is set, pressing any of the color button will trigger the corresponding LED to turn on. It also clears the Strobe Order.

**Note:** *This mode will produce an ERROR if the Arduino has not been connected.*

### Set Order

When this mode is selected, pressing any of the color buttons will place them into the Strobe Order List. This is the array that will be sent to the ```settings.json``` file.

## 4. Stim GUI

Opened when the ```stim.jar``` file is executed.

![Stim GUI](https://imgur.com/nl0kls4.png)

## 5. Preview GUI

## 6. Settings Deployed