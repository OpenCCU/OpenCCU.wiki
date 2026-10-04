<img src="images/ova/synology/synology-schritt0.png" width="250px" align="right">

If you already own a **DiskStation** NAS sold by **Synology** and can use the **[Virtual Machine Manager (VMM)](https://www.synology.com/en-global/dsm/feature/virtual_machine_manager)** package on it, you can conveniently deploy a **virtual OpenCCU** with it. The following step-by-step guide walks you through the **basic installation**.

## Requirements

* A Synology NAS with **Virtual Machine Manager** installed.
* For the virtual machine: 2 CPU cores, 2 GB of RAM and a virtual disk with at least 6 GB (recommended: 8 GB).
* A [supported USB or network-based radio module](en.Introduction#requirements), e.g. `HmIP-RFUSB`, `HB-RF-USB-2` or `HB-RF-ETH`.

> **Note:** For the **initial installation** under Synology VMM, the **`*.ova`** is required. The **`*-ova.zip`** is used exclusively for **later WebUI-based updates** of the already installed VM.

## Installation

1. **Download**
   Download the latest **`*.ova`** from **[Releases](https://github.com/OpenCCU/OpenCCU/releases/latest)**.

2. **Import the virtual machine**
   Log in to the Synology web interface, open **Virtual Machine Manager** and create a new VM via **"Virtual Machine → Import"**.
   ![](images/ova/synology/synology-schritt1.png)

3. **Select the import format**
   Select **"OVA"** as the import format.
   ![](images/ova/synology/synology-schritt2.png)

4. **Select the import method**
   Select **"Upload a file from PC"** and click **"Browse"** to select the previously downloaded **`*.ova`**.
   ![](images/ova/synology/synology-schritt3.png)

5. **Define the storage location**
   Select the **target storage volume** for the new VM.
   ![](images/ova/synology/synology-schritt4.png)

6. **Check the configuration**
   Check the imported configuration and adjust it if necessary. In particular, make sure to select **"VMVGA"** under **video card**.
   ![](images/ova/synology/synology-schritt5.png)

7. **Set the virtual disk size**
   Define the desired size of the virtual disk (at least **6 GB**, recommended **8 GB**) and enable the checkbox at the bottom.
   ![](images/ova/synology/synology-schritt6.png)

8. **Select the disk controller**
   In the same dialog, click the **gear icon** and set **"VirtIO SCSI Controller"** as the disk controller.
   ![](images/ova/synology/synology-schritt6.1.png)

9. **Configure the network adapter**
   Click the **gear icon** next to the network adapter again and set **"Model" → `virtio`**.
   ![](images/ova/synology/synology-schritt6.2.png)

10. **Add a USB controller**
    Under **"Other settings"**, make sure that a **USB controller** has been added.
    ![](images/ova/synology/synology-schritt7.png)

11. **Assign the USB radio module (optional)**
    Assign the **USB radio module** used (e.g. **`HB-RF-USB-2`**) to the VM.
    ![](images/ova/synology/synology-schritt8.png)

12. **First start**
    Start the VM. The startup should be visible in the **virtual console**. After a successful start, OpenCCU obtains an IP address; open the WebUI at **`http://openccu/`** (alternatively, the IP address assigned via DHCP). The technical information, in which the passed-through radio module should also be visible, can be displayed on the help page of the WebUI. Afterwards, the [first steps after installation](en.Installation#first-steps-after-installation) help with the further setup.

## Updates

Updates are performed via the [update function of the WebUI](en.Administration#firmware-updateupgrade) or manually with the `*-ova.zip` archive.

## Uninstallation

Information on uninstallation can be found under [Uninstallation](Deinstallation) _(DE)_.
