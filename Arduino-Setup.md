An **[Arduino](https://www.arduino.cc/)** is required to sync the exposure of the main imaging camera to both the strobing of the LED array as well as the exposure of any additional cameras.

## Settings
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