# w/ Solis

## From a Command Prompt
To run an acquisition which utilizes Solis' built in user interface, open a command prompt and run the ```wfom``` command using the ```-s``` or ```--solis``` option. For example:

```
wfom -s
```
or
```
wfom --solis
```

## From Python
To initialize ```OpenWFOM``` via its Python Package, simply import the ```solis``` module from the ```openwfom``` package, and initialize the ```Solis``` class.

```python
from openwfom import solis

andor = solis.Solis()

andor.preview()

```

# w/o Solis (Headless)

## From a Command Prompt

```OpenWFOM``` will automatically use the Andor SDK3 and be run headless if no options are entered, i.e. :

```
wfom
```

## From Python

To run an initialize a headless instance of ```OpenWFOM``` using Python, import

```python
from 
```