<img src="images/ova/qnap/qnap-schritt0.png" width="250px" align="right">

If your QNAP NAS supports the **Virtualization Station** package, you can conveniently deploy a **virtual OpenCCU** with it. The following step-by-step guide walks you through the **basic installation**.

## Requirements

* A QNAP NAS with **Virtualization Station** installed.
* For the virtual machine: 2 CPU cores, 2 GB of RAM and a virtual disk with at least 6 GB (recommended: 8 GB).
* A [supported USB or network-based radio module](en.Introduction#requirements), e.g. `HmIP-RFUSB`, `HB-RF-USB-2` or `HB-RF-ETH`.

> **Note:** For the **initial installation** on QNAP, the **`*.ova`** is required. The **`*-ova.zip`** is intended exclusively for **later WebUI updates** of the already installed VM.

## Installation

1. **Download**
   Download the latest **`*.ova`** from **[Releases](https://github.com/OpenCCU/OpenCCU/releases/latest)**.

2. **Import the VM**
   Log in to the QNAP web interface, open **Virtualization Station** and click **"Import VM"** in the upper right corner.
   ![](images/ova/qnap/qnap-schritt1.png)

3. **Select the import method**
   Select **"Upload a file from PC"** and click **"Browse"** to select the previously downloaded **`*.ova`**.
   ![](images/ova/qnap/qnap-schritt2.png)

4. **Define the storage location**
   Select the **target storage volume** for the new VM.
   ![](images/ova/qnap/qnap-schritt3.png)

5. **Disable autostart for now**
   Open **"Advanced Settings"** and **disable the automatic start** after the import (some adjustments are still necessary before the first start).
   ![](images/ova/qnap/qnap-schritt4.png)

6. **Start the import**
   Start the import and wait in the main window until the process has completed.
   ![](images/ova/qnap/qnap-schritt5.png)

7. **Enlarge the virtual disk**
   Before the first start, enlarge the **virtual disk** (recommended **8 GB**) so that `/usr/local` has sufficient space.
   ![](images/ova/qnap/qnap-schritt6.png)

8. **Set the graphics output**
   Under **"Video"**, select **"VMVGA"** as the adapter so that the console output works correctly.

9. **Configure USB passthrough** (if a USB radio module is used)
   Open **"USB → Connect device"** …
   ![](images/ova/qnap/qnap-schritt7.png)

10. **Assign the USB radio module**
    … and select your **USB radio module** to assign it to the VM.
    ![](images/ova/qnap/qnap-schritt8.png)

11. **First start**
    Start the VM. You should see the startup in the **virtual console**. After a successful start, OpenCCU reports in the network; then open the WebUI at **`http://openccu/`** (or via the **IP address** assigned via DHCP). Afterwards, the [first steps after installation](en.Installation#first-steps-after-installation) help with the further setup.

## Updates

Updates are performed via the [update function of the WebUI](en.Administration#firmware-updateupgrade) or manually with the `*-ova.zip` archive.

## Uninstallation

Information on uninstallation can be found under [Uninstallation](Deinstallation) _(DE)_.
