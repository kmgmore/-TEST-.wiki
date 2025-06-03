# References and Helpful Resources

### Raspberry Pi

https://pinout.xyz/

### Flir Lepton

Lepton 3.5 with radiometery: 56° HFOV, 71° diagonal (f/1.1 silicon doublet)

[Home · groupgets/LeptonModule Wiki · GitHub](https://github.com/groupgets/LeptonModule/wiki)

[Flir Lepton Thermal Camera Breakout | Hackaday.io](https://hackaday.io/project/3000-flir-lepton-thermal-camera-breakout)

[GitHub - maxritter/diy-thermocam: A do-it-yourself thermal imager, compatible with the FLIR Lepton 2.5, 3.1R and 3.5 sensor with Arduino firmware](https://github.com/maxritter/diy-thermocam)

[GitHub - themainframe/leptonic: A web GUI and several utilities for working with FLIR® Lepton® 3 LWIR camera modules.](https://github.com/themainframe/leptonic)

[Flir Lepton hacking](https://www.electricstuff.co.uk/lepton.html)

[GitHub - groupgets/LeptonModule: Code for getting started with the FLIR Lepton breakout board](https://github.com/groupgets/LeptonModule)

[FLIR Lepton Hookup Guide - SparkFun Learn](https://learn.sparkfun.com/tutorials/flir-lepton-hookup-guide)

[Lepton/docs/RaspberryPiGuide.md at main · FLIR/Lepton · GitHub](https://github.com/FLIR/Lepton/blob/main/docs/RaspberryPiGuide.md)

https://groups.google.com/g/flir-lepton?pli=1

[GitHub - alexanderdyson/openmv_flir_object_detection](https://github.com/alexanderdyson/openmv_flir_object_detection)

[GitHub - danjulio/lepton: Code and libraries to use a FLIR Lepton Thermal Imaging Camera Module](https://github.com/danjulio/lepton/)

[lepton/raspberrypi at master · danjulio/lepton · GitHub](https://github.com/danjulio/lepton/tree/master/raspberrypi)

https://anthony.lepors.fr/raspi-thermo-cam/installation-de-leptonmodule/

https://www.pureengineering.com/projects/lepton

[GitHub - lukevanhorn/Lepton3: Lepton 3 for the Raspberry Pi](https://github.com/lukevanhorn/Lepton3)

### UUGear WittyPi4

Alternative implementation using more standard modern Linux subsystems: https://github.com/trackIT-Systems/wittypi4 - will investigate later Python interface to WittyPi4: https://github.com/Eagleshot/WittyPi4Python

Note that the stock software disables network time sync software like Chrony, systemd-timesyncd, ntpd, etc.,

### Multitech mDot LoRa module

https://os.mbed.com/cookbook/Interfacing-with-Python

https://os.mbed.com/cookbook/Interfacing-Using-RPC

With mbed being EoL'd by ARM, consider mbed community edition for future work: https://github.com/mbed-ce

GCC ARM toolchain can be used for mbed in place of ARM CC

### Voltaic Battery

["The two USB-A ports function the same. Connecting a USB-A cable activates a mechanical switch, which puts the battery into Always On mode. Removing the cable puts that battery into Auto Off mode. If you supply power into the battery via the top USB-C PD port, the Always On function of the USB-A ports is deactivated. We recommend using the side port for power input in any Always On application."](https://blog.voltaicsystems.com/updated-usb-c-pd-and-always-on-for-v25-v50-v75-batteries/)

### Quectel Cellular Modem

### IR CUT Camera

Our (OV5647 sensor) camera stats:

CCD size: 1/4 inch

Aperture(F): 1.8

Focal Length: 3.6 mm (adjustable)

Field of View: 72 degrees