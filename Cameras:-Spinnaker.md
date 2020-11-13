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