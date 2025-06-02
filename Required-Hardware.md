## WaterCam Unit 

- [Raspberry Pi 4B](https://www.adafruit.com/product/4292)

- [Copper or aluminum heatsink](https://www.amazon.com/GeeekPi-Heatsinks-Conductive-Electronic-Compatible/dp/B0C7Z27Q3R) for Raspberry Pi

- [Case 150x150x90 mm or larger](https://www.amazon.com/LMioEtool-Dustproof-Waterproof-Electrical-Transparent/dp/B07PK84N5D)

- [Optical Camera w/ controllable NIR filter (IR-CUT)](https://www.amazon.com/Dorhea-Raspberry-Camera-Automatic-Adjustable/dp/B07DNSSDGG/136-0027955-5919373) - should come with a ribbon cable to connect to the Pi 4B

- WittyPi 4 power management: [Witty Pi 4 HAT - RTC & Power Management for Raspberry Pi : ID 5704 : Adafruit Industries](https://www.adafruit.com/product/5704)

Witty Pi 4 supports 3A power output for the Raspberry Pi 4

[CR2032 Battery for WittyPi 4](https://www.adafruit.com/product/654)

- Flir Lepton 3.5 and Flir Breakout Board v2

  - [Flir Breakout board 2.0](https://www.mouser.com/ProductDetail/Teledyne-FLIR-Lepton/250-0577-00?qs=DRkmTr78QARne0IUCYtsyA%3D%3D)

  - [Flir Lepton 3.5](https://www.mouser.com/ProductDetail/Teledyne-FLIR-Lepton/500-0771-01?qs=DRkmTr78QAQNv%2FBEKfCn%252BQ%3D%3D)

- [Female/Female Jumper Wires](https://www.adafruit.com/product/266) - to connect Flir until we get a custom PCB made

- LWIR (8-14 micron range) transmission window material to protect Flir - [Edmund Optics](https://www.edmundoptics.com/f/infrared-ir-material-windows/12440/)

- [Stemma QT header cables to connect Adafruit sensors to Pi](https://www.adafruit.com/product/4397)

- plus [Stemma QT to Stemma QT cable](https://www.adafruit.com/product/4210) for chaining Adafruit sensors to other Adafruit sensors

- [Adafruit BNO085 IMU](https://www.adafruit.com/product/4754) or 055 IMU- for motion detection / orientation reporting

- [Adafruit AHT20](https://www.adafruit.com/product/4566) Temperature and Humidity Sensor - for monitoring device health

- [Voltaic V50 Battery](https://voltaicsystems.com/v50/)

<details closed>

 <summary> Other batteries, such as the V75, work but we recommend the V50. </summary>

</br> 

> We are using Voltaic battery packs because they do not auto-shutdown during low power draw, which is important for this system as it will be in low-power mode most of the time and losing power then would prevent it from starting back up. They are intended to be directly charged from 6V solar panels using a barrel jack to usb-c (micro for older versions) adapter. If using a battery that is not always-on configure the WittyPi to draw more power when idle to avoid losing power.
</details>

- [Solar Panel](https://voltaicsystems.com/10-watt-panel-etfe/) - 6 volt panel if charging Voltaic battery pack directly

- MicroSD card - preferably higher capacity than needed (at least 64GB), consider "high endurance" or "industrial" (for temperature tolerance) cards: https://www.dzombak.com/blog/2023/12/Choosing-the-right-SD-card-for-your-Pi.html

Example: [SanDisk High Endurance microSD](https://shop.sandisk.com/products/memory-cards/microsd-cards/sandisk-high-endurance-uhs-i-microsd?sku=SDSQQNR-064G-GN6IA)

Test the SD cards with F3 Fight Flash Fraud to verify they are legit: https://github.com/AltraMayor/f3

       TODO: Alternatively boot from USB SSD - this has pros/cons

- Dual USB-A to single USB-C cable to connect Voltaic power pack to WittyPi 4, preferably with right angle connectors for smaller cases. Only the USB-A ports on the Voltaic packs are always on, and each outputs 2.5A max, 3A together, so we need a Y power adapter.

- Cellular modem with USB Adapter board:

[Quectel EC25 Cellular Modem](https://www.amazon.com/Quectel-LTE-EC25-AF-Mini-PCIe/dp/B082SL8KY1)

[Cell Modem USB Carrier/Adapter with SIM Card Slot](https://www.amazon.com/gp/product/B07YY5967K)

[Antennas for Modem and GPS](https://www.amazon.com/Antenna-698-2700MHZ-Universal-Directional-Wireless/dp/B08XBSYT8N) - need 3 antennas, 2 for cellular and 1 for GPS

[Cables to connect Antennas to Cell Modem](https://www.amazon.com/Coaxial-Pigtail-Antenna-Bulkhead-Extender/dp/B098QH631G) - get appropriate cables to connect to uFL on the cellular board. SMA male antennas need SMA female cables, RP-SMA antennas likewise need the correct cables.

[USB A Right Angle Up Adapter Cable for Modem](https://www.amazon.com/Antrader-Degree-Extension-Converter-Adapter/dp/B07F7Y21GW) - if the modem board does not otherwise fit in your case. The 150x150x90 case is too small to directly install the modem into the USB port on the Raspberry Pi.

SIM Card for Cell Modem - 1nce for example has a data plan targeting IoT devices

- [Multitech mDot LoRa module](https://www.multitech.com/brands/multiconnect-mdot)

[Antenna for mDot](https://www.amazon.com/915MHz-LoRa-Antenna-Indoor-Cable/dp/B0CTXKBMH9) - RP-SMA connector needed on 915 MHz antenna

[Female-Female 2.54 to 2.0mm Jumper Wires](https://www.adafruit.com/product/1919) - 2mm pitch header cables for connecting mDot to Raspberry Pi until we get a custom PCB made

- Cable gland to let solar panel power cable into case

## optional items we are evaluating

Anti-fog spray/hydrophobic coating for lens

Desiccant packs - for example https://sensorpros.com/products/druck-dri-can-desiccant?variant=3272716801 or https://www.amazon.com/Silica-Gel-Packets-Indicating-Electronics/dp/B0B2DNLZ4K - will need to be dried for reuse

Tools and accessories - do not order multiples

[Conformal coating](https://www.digikey.com/en/products/detail/mg-chemicals/419D-55ML/9657990) to protect electronics from water - make sure it is not applied to any connectors

Silicone sealant for water-resistance - use to seal holes in case

Ethernet cable - so you can connect to a network for updates and initial configuration. I shared the WiFi connection on my laptop with the Pi over Ethernet using Network Manager's connection sharing on Linux. Other operating systems have similar functionality.

[Serial TTL USB adapter cable](https://www.adafruit.com/product/954) - useful for logging into the Pi before networking has been configured, and for debugging/troubleshooting.

Drill for creating openings in case for cable gland, antenna sockets (if antennas don't fit in the case or need to be external), and camera aperatures

microSD reader if you do not have one