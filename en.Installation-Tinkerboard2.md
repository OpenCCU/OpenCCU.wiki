When using an **ASUS Tinker Board 2** or **Tinker Board 2S** as the hardware platform for **OpenCCU**, the basic installation is performed as follows.

> [!NOTE]
> The original **ASUS Tinker Board** and **Tinker Board S** are no longer supported (see [Tinker Board](en.Installation-Tinkerboard)).

## Requirements

* An **ASUS Tinker Board 2** or **Tinker Board 2S**.
* A **microSD card** with at least **8 GB** – on the **Tinker Board 2S**, alternatively the internal **eMMC** (see [Installation on the eMMC (Tinker Board 2S)](#installation-on-the-emmc-tinker-board-2s)).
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

## Installation on the eMMC (Tinker Board 2S)

The **Tinker Board 2S** has an internal **eMMC storage** on which OpenCCU can be installed instead of a microSD card. For this, the eMMC is provided to a computer as a USB mass storage device (UMS) via **USB Type-C** and written there just like a microSD card (see also the ASUS guides [How to Flash Tinker Board 2 OS](https://www.asus.com/support/faq/1055406/) and [How to Recover a Failed Flash of Tinker Board 2](https://www.asus.com/support/faq/1055407/)).

**Initial installation (factory state):**

1. Make sure that **no microSD card** is inserted.
2. Connect the Tinker Board 2S to the computer with a **USB Type-C cable** (with data lines) and then connect the **power supply**.
3. The factory-installed U-Boot automatically starts in **UMS mode**; the eMMC appears as a drive on the computer.
4. Write the extracted **`*.img`** to this drive using an imaging tool (e.g. Raspberry Pi Imager via "Use custom").
5. Disconnect the USB Type-C cable and the power supply and continue with [step 5 of the installation](#installation).

**Rewriting or recovery:**
After OpenCCU has been installed, the U-Boot of OpenCCU is located on the eMMC; the UMS mode may then no longer be available. In this case:

1. Prepare a microSD card with a **Tinker Board 2S image from ASUS** and insert it.
2. Move jumper **J3** from "Disabled" to **"MASKROM (Recovery)"**.
3. Connect the board to the computer via USB Type-C and connect the power supply; the eMMC appears as a drive again and can be written with the OpenCCU `*.img`.
4. Then disconnect the power supply and USB cable, set jumper **J3** back to **"Disabled"** and remove the microSD card.

> [!NOTE]
> An inserted **microSD card** takes **precedence** over the eMMC during startup. For operation from the eMMC, no microSD card must therefore be inserted.

## Updates

Updates are performed via the [update function of the WebUI](en.Administration#firmware-updateupgrade) or manually with the `*-tinkerboard2.zip` archive.

## Uninstallation

Information on uninstallation can be found under [Uninstallation](en.Uninstallation).
