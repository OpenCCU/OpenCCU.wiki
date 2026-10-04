<img src="images/ova/player/player_schritt0.jpg" width="250px" align="right">

If you use **VMware Workstation** (or the former **VMware Workstation Player**) for virtualization on Windows or Linux, you can perform a **basic installation** of a virtual **OpenCCU** system with the following step-by-step guide.

> [!NOTE]
> **VMware Workstation Player** is no longer offered by Broadcom. Instead, **VMware Workstation Pro** is available free of charge for personal use. The following guide applies accordingly to both variants.

## Requirements

* A computer with **VMware Workstation Pro** or **Workstation Player** installed.
* For the virtual machine: 2 CPU cores, 2 GB of RAM and a virtual disk with at least 6 GB (recommended: 8 GB).
* A [supported USB or network-based radio module](en.Introduction#requirements), e.g. `HmIP-RFUSB`, `HB-RF-USB-2` or `HB-RF-ETH`.

## Installation

1. **Download**
   For the installation, the **`*.ova`** is used. Download it from **[Releases](https://github.com/OpenCCU/OpenCCU/releases/latest)**.
   *Note:* The **`*-ova.zip`** is only required for **later WebUI-based updates** of an already installed VM.

2. **Extract the OVA**
   If the **`*.ova`** cannot be opened directly, extract the file with a suitable tool (e.g. **7-Zip**, **tar**). This creates the three files **`OpenCCU.ovf`**, **`OpenCCU.vmdk`** and **`OpenCCU.mf`**. Please **delete** the **`OpenCCU.mf`**.

3. **Import the virtual machine via `*.ovf`**
   In the VMware Workstation user interface, select **"Open a Virtual Machine"** and in the following dialog select the **`*.ova`** or the **`OpenCCU.ovf`** from the previous step.
   ![](images/ova/player/player_schritt1.jpg)

4. **Select the storage location**
   In the next window, enter a **name** for the VM, select the **target storage location** and complete with **"Import"**.
   ![](images/ova/player/player_schritt2.jpg)

5. **Open the machine settings**
   The VM now appears in the overview. Select it and click **"Edit virtual machine settings"**.
   ![](images/ova/player/player_schritt3.jpg)

6. **Adjust the USB configuration and disk**
   Under **"USB Controller"**, change the **USB compatibility** from **USB 1.1** to **USB 2.0** (or higher). Under **"Hard Disk"**, the virtual disk can be enlarged via **"Expand…"** (recommended **8 GB**). Then save with **"OK"**.
   ![](images/ova/player/player_schritt4.jpg)

7. **Connect the USB device automatically (optional)**
   So that the USB radio module is automatically connected to the VM at every start, open the **`*.vmx`** file in the target directory of the VM with a text editor and add a line with the USB ID (vendor ID:product ID) of the radio module at the end, e.g. for an **`HmIP-RFUSB`**:
   ```
   usb.autoConnect.device0 = "0x1b1f:0xc020"
   ```
   The USB IDs of the common radio modules are:

   | Radio module | USB ID |
   | --- | --- |
   | `HmIP-RFUSB` | `0x1b1f:0xc020` |
   | `HB-RF-USB` | `0x0403:0x6f70` |
   | `HB-RF-USB-2` | `0x10c4:0x8c07` |

8. **First start**
   Now the virtual OpenCCU can be **started**. The **startup** can be seen in the virtual console. Afterwards, the VM reports in the network with an **IP address**. Then open the **WebUI** in a web browser at **`http://openccu/`** (alternatively, via the **IP address** assigned via DHCP). Afterwards, the [first steps after installation](en.Installation#first-steps-after-installation) help with the further setup.

## Updates

Updates are performed via the [update function of the WebUI](en.Administration#firmware-updateupgrade) or manually with the `*-ova.zip` archive.

## Uninstallation

Information on uninstallation can be found under [Uninstallation](Deinstallation) _(DE)_.
