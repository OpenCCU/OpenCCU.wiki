When using an **ASUS Tinker Board 2** or **Tinker Board 2S** as the hardware platform for **OpenCCU**, the basic installation is performed as follows.

> [!NOTE]
> The original **ASUS Tinker Board** and **Tinker Board S** are no longer supported (see [Tinker Board](en.Installation-Tinkerboard)).

## Requirements

* An **ASUS Tinker Board 2** or **Tinker Board 2S**.
* A **microSD card** with at least **8 GB**.
* A [supported radio module](en.Introduction#requirements): the `RPI-RF-MOD` or `HM-MOD-RPI-PCB` can be plugged directly onto the GPIO header of the Tinker Board 2; alternatively, USB radio modules (e.g. `HmIP-RFUSB`, `HB-RF-USB-2`) or an `HB-RF-ETH` can be used.
* A computer with a card reader and an imaging tool, e.g. the [Raspberry Pi Imager](https://www.raspberrypi.com/software/).

## Installation

1. **Download the release**
   Download the file **`OpenCCU-X.XX.XX.YYYYMMDD-tinkerboard2.zip`** from **[Releases](https://github.com/OpenCCU/OpenCCU/releases/latest)**.

2. **Extract the ZIP**
   Extract the archive using a suitable tool; an **`*.img`** file is then available.

3. **Write the image**
   Write the **`*.img`** to the **microSD card** using an imaging tool (e.g. Raspberry Pi Imager via "Use custom"); all data will be erased.

4. **Insert the microSD card**
   Insert the prepared card into the microSD card slot of the Tinker Board 2.

5. **Connect the radio module**
   Either plug the **`RPI-RF-MOD`** (or `HM-MOD-RPI-PCB`) **onto the GPIO header** **or** connect a **USB radio module**.

6. **Put into operation**
   Connect the Tinker Board 2 to the local network via an **Ethernet cable** and connect the **power supply**.

7. **Observe the startup**
   The board starts automatically. The **status LEDs** indicate the boot process (see [Status LED Function](en.Administration#status-led-function)); the **first start** may take **a little longer**.

8. **Connect to the WebUI**
   Open **`http://openccu/`** in your browser (alternatively, use the IP address assigned via DHCP) to open the **OpenCCU WebUI**. Afterwards, the [first steps after installation](en.Installation#first-steps-after-installation) help with the further setup.

## Updates

Updates are performed via the [update function of the WebUI](en.Administration#firmware-updateupgrade) or manually with the `*-tinkerboard2.zip` archive.

## Uninstallation

Information on uninstallation can be found under [Uninstallation](Deinstallation) _(DE)_.
