# Using OpenWFOM

As outlined in the README on the [OpenWFOM repository](https://github.com/ryan-byrne/wfom), there are two ways to run the ```wfom``` script, via Python Package or command line. ***In this example, we will be using the command line tool.***

To begin an acquisition, simply run the script from CMD:

```
C:/wfom/>python wfom.py
```

***Note:*** Because the default options were used, the script will run with **command line prints** and **ERROR prompts**. For more on OpenWFOM's command line options, refer to [the README.](https://github.com/ryan-byrne/wfom/blob/master/README.md#command-line-arguments)

# The GUI's

While ```wfom``` runs on the computer, the user will be prompted with a series of **five** GUIs, which have each been written in Java and set the values of the ```settings.json``` file, update the ```archive.json``` file, as well as perform a variety of other functions.

Before diving too far into the GUI's, the ```settings.json``` and ```archive.json``` files should be discussed a bit further.

## JSON

First, [JSON](https://www.json.org/json-en.html) is a lightweight data interchange format. It is also language independent. Because OpenWFOM utilizes both Java and Python, this makes JSON ideal for storing the camera settings, timestamps, etc. of our WFOM tests.

It also allows for a variety of data structures (i.e. objects, arrays, strings), each of which must be stored during the execution of ```wfom```.

An example of how a JSON file would store information, in this case the *uni, mouse, and timestamp* from the output of the ```info.jar``` is shown below.

```
{
  "info": {
    "uni": "",
    "mouse": "cm102",
    "timestamp": "22-04-2020 16:49:53"
  },
  "status": 2
}
```

## Settings Status Flag

As can be seen above, each GUI will leave a particular status flag within ```settings.json```. This flag is then read by the ```wfom.py``` script to decide which command to run next. The status flags assigned to each command are:
```
    0: Begin Acquisition
    1: Open Info GUI
    2: Open Camera GUI
    3: Open Strobe GUI
    4: Open Stim GUI
    5: Open Preview GUI
    6: Settings Deployed
```

## Archive

The second JSON file used by OpenWFOM is ```archive.json```, which locally stores:
* Previously saved settings
* Previously used mice (and number of runs)

## 1. Info GUI

Opened when the ```info.jar``` file is executed.

![Info GUI](https://imgur.com/dSuRcU4.png)

The **Info GUI** creates the ```settings.json``` file and populates it with:
* The UNI (or User ID of the person conducting the test)
* The mouse number

***NOTE:*** The **Info GUI** can also fully populate the ```settings.json``` file if ```Use Existing Settings``` is selected.

If the mouse number has been used before, it updates ```archive.json``` to increase the number of runs the mouse has been used for.

## 2. Camera GUI

Opened when the ```camera.jar``` file is executed.

![Camera GUI](https://imgur.com/JHiVaWR.png)

## 3. Strobe GUI

Opened when the ```strobe.jar``` file is executed.

![Strobe GUI](https://imgur.com/JeFiL8Z.png)

## 4. Stim GUI

Opened when the ```stim.jar``` file is executed.

![Stim GUI](https://imgur.com/nl0kls4.png)

## 5. Preview GUI

## 6. Settings Deployed