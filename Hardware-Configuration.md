### Hardware Configuration

#### Specifications

| Component | Description |
| --- | --- |
| CPU | Intel Xeon W-2265 - 19.25MB Cache - 3.50 GHz - 12 Core, 24 Thread - TDP: 165W |
| Memory | SJ Hynix - 512GB DDR4-3200AA (PC4-25600) ECC\* - 8x 64GB DIMMs |
| GPU | Nvidia GeForce RTX 3080 Ti - PCIe 4.0 x16 - 12GB GDDR6 - Clock: 1370 MHz - Max TDP: 350W |
| Boot Storage | 1TB NVMe SSD |
| Data Storage | 8TB 7.2KRPM SATA HDD |
| PSU | 1x Dell 950W Switching Power Supply |
| Chassis | Dell Precision 5820 |

\*Intel specifies that only DDR4-2933 is compatible with the Xeon W-2265, yet this configuration does seem to work currently.

![](https://github.com/madmax-codewarrior-0/osu-forestry-rda-machine/raw/main/photos/forestry-rda-inside.jpg)

Seen above:

* The RTX 3080 Ti is located in **PCIe Slot 4**. 
  * This is because the [BIOS](https://github.com/madmax-codewarrior-0/osu-forestry-rda-machine/wiki/BIOS-Settings#pcie-bus-allocation) can dedicate the most resources there.
  * Cables located below (relative to the photo angle) the GPU are positioned such that they will not interfere with the GPU fans.

* **The chassis is laying flat**. This is important as the PCIe slots on the motherboard are not supported or reinforced whatsoever. 
  * The 3080 Ti is quite a heavy GPU card, being mostly heatsink, and very well could break the PCIe slot(s) over time.
  * The 3080 Ti also is not mounted to the PCIe bracket slots with a screw or "secure" mechanism. Vibration or jostling should be kept to an absolute minimum.

---

![](https://github.com/madmax-codewarrior-0/osu-forestry-rda-machine/raw/main/photos/forestry-rda-front.jpg)

Seen above:

* **The 256GB NVMe has been removed**.
  * The storage controller "has a hard time" with multiple NVMe drives populated. We have yet to discover why it will not allow multiple drives to be present and available to all operating systems.
  * The NVMe "chip" has been physically removed from the sliding caddie, returned separately to the machine maintainer(s), and the caddie returned to the slot in the chassis.