<img src="images/ova/virtualbox/vbox-schritt0.png" width="250px" align="right">

If you use **Oracle VirtualBox** as your virtualization environment, you can perform a **basic OpenCCU installation** with the following step-by-step guide.

## Requirements

* A computer with **VirtualBox** installed (incl. the Extension Pack for USB 2.0 support).
* For the virtual machine: 2 CPU cores, 2 GB of RAM and a virtual disk with at least 6 GB (recommended: 8 GB).
* A [supported USB or network-based radio module](en.Introduction#requirements), e.g. `HmIP-RFUSB`, `HB-RF-USB-2` or `HB-RF-ETH`.

> **Note:** For the **initial installation** under VirtualBox, the **`*.ova`** is used. The **`*-ova.zip`** is **only** required for **later WebUI-based updates** of an already installed VM.

## Installation

1. **Download**
   Download the latest **`*.ova`** from **[Releases](https://github.com/OpenCCU/OpenCCU/releases/latest)**.

2. **Import the appliance**
   Open the graphical user interface of VirtualBox and select **"Import Appliance"** to create a new VM.
   ![](images/ova/virtualbox/vbox-schritt1.png)

3. **Check/adjust the settings**
   In the following dialog, **check** the suggested settings and **adjust** them if necessary.
   ![](images/ova/virtualbox/vbox-schritt2.png)

4. **Open the virtual disk in the media manager**
   After the import, switch to the **Virtual Media Manager**.
   ![](images/ova/virtualbox/vbox-schritt3.png)

5. **Adjust the disk size**
   Select the virtual disk of the OpenCCU VM created during the import, open **"Properties"** and **enlarge** the capacity using the slider (recommended **8 GB**) so that `/usr/local` has sufficient space.
   ![](images/ova/virtualbox/vbox-schritt4.png)

6. **Optimize the VM settings**
   Open **"Settings"** of the new VM.
   ![](images/ova/virtualbox/vbox-schritt5.png)

   - **USB passthrough:** Set the **USB controller** to **USB 2.0 (OHCI + EHCI)** or higher. If you use an **`HmIP-RFUSB`** or a radio module via **`HB-RF-USB`/`HB-RF-USB-2`**, **pass the device through to the VM**: click the **USB plug with "+"** on the right and select the corresponding device.
     **Tip:** Under Windows, the USB board is sometimes not detected correctly after **standby/restart**. In this case, additionally add the **USB hub** or the **FTDI device** as a filter.
     ![](images/ova/virtualbox/vbox-schritt6.png)

   - **Paravirtualization:** Set the **paravirtualization** to **"KVM"** to avoid problems with inaccurate **time synchronization**.
     ![](images/ova/virtualbox/vbox-schritt7.png)

7. **First start**
   Start the VM. You should see the startup in the **virtual console**. After a successful start, OpenCCU reports in the network. Then open the WebUI at **`http://openccu/`** (or via the **IP address** assigned via DHCP). Afterwards, the [first steps after installation](en.Installation#first-steps-after-installation) help with the further setup.

## Updates

Updates are performed via the [update function of the WebUI](en.Administration#firmware-updateupgrade) or manually with the `*-ova.zip` archive.

## Uninstallation

Information on uninstallation can be found under [Uninstallation](Deinstallation) _(DE)_.
