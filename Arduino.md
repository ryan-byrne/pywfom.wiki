An **[Arduino](https://www.arduino.cc/)** is required to sync the exposure of the main imaging camera to both the strobing of the LED array as well as the exposure of any additional cameras.

## Installing Code

1. Connect your PC to the desired **Arduino** via USB (_[Mega-2560](https://store.arduino.cc/usa/mega-2560-r3) is suggested for its superior performance and reliability_)
2. Download **[the latest version of the Arduino code](https://github.com/ryan-byrne/pywfom/blob/master/pywfom/utils/pywfom_v0_0_1/pywfom_v0_0_1.ino)**
3. Open the code in the **[Arduino IDE](https://www.arduino.cc/en/Main.Software)** and deploy it to your device

Your **Arduino** is now able to receive settings from ```pywfom```.

## Settings

Settings are established on the **Arduino** via **Serial Messages** sent from the ```pywfom``` package, which the **Arduino** knows to interpret as particular commands.

For example, ```pywfom``` sending the message ```p6p7p10p``` sets the **LED Pins** on the **Arduino** to ```6```, ```7```, and ```10```.

Other settings can be found below (with example messages in parenthesis).

### LEDs
* **LED Pins** (*i.e.* ```p6p7p10p```) - Sets the pins to be controlled and strobed as `LEDs`
* **Toggle LED** (*i.e.* ```T10```) - Toggles the LED at a specified pin (on/off)
* **Strobe LEDs** (*i.e.* ```S```) - Toggles whether the LEDs are strobing
* **Clear LEDs** (*i.e.* ```c```) - Turns off all LEDs

### Trigger
* **Trigger Pin** (*i.e.* ```t5```) - Sets the pins that looks for a trigger from the main camera

### Stim
* **Stim Pins** (*i.e.* ```s13s15s17```) - Sets the pins to be used for Stim
* **Stim Function** (*i.e.* ```f5.0f7.0f10.0```) - Sets stim function (pre stim, stim, and post stim)

### Encoders
* **Encoder Pins** (*i.e.* ```e6e7e10e12e13e15e```) - Sets the pins to be monitored for rotary encoders

### Clear
* **Clear all settings** (*i.e.* ```C```) - Clears all settings from the Arduino

## Format in ```config.json```

Within ```config.json```, the settings are formatted as:

```json
  "arduino": {
    "port": "COM4",
    "strobing": {
      "leds":[
        {
          "name":"blue",
          "pin":7
        },
        {
          "name":"green",
          "pin":8
        }
      ],
      "trigger":5
    },
    "stim": [
      {
        "name":"default",
        "type":"2PinStepper",
        "pins":[5,6],
        "pre_stim":4.0,
        "stim":7.0,
        "post_stim":8.0
      }

    ]
```
***NOTE:*** It is **highly recommended** you edit any settings from the [```pywfom``` GUI](), to prevent mishandled information and/or data in ```config.json```.

## Wiring

Once your settings have been sent to the **Arduino**, it's time to wire your **cameras** and **LED Drivers**.
