<img src="images/ova/esxi/esxi-schritt0.png" width="250px" align="right">

If you use **VMware ESXi** as your virtualization environment, you can perform a **basic installation of OpenCCU** with the following steps.

> [!NOTE]
> After the acquisition of VMware by Broadcom, the license terms for VMware ESXi have changed several times. Please check beforehand under which conditions the ESXi version used may be operated.

## Requirements

* A VMware ESXi host version **5.5** or newer.
* For the virtual machine: 2 CPU cores, 2 GB of RAM and a virtual disk with at least 6 GB (recommended: 8 GB).
* A [supported USB or network-based radio module](en.Introduction#requirements), e.g. `HmIP-RFUSB`, `HB-RF-USB-2` or `HB-RF-ETH`.

> **Note:** For the **initial installation**, the **`*.ova`** is used. The **`*-ova.zip`** is **only** required for **later WebUI-based updates** of an already installed VM.

## Installation

1. **Download**
   Download the latest **`*.ova`** from **[Releases](https://github.com/OpenCCU/OpenCCU/releases/latest)**.

2. **Import the VM from the OVA**
   Log in to the **ESXi host client** (web interface) and select
   **"Host → Create/Register VM → Deploy a virtual machine from an OVF or OVA file"**.
   ![](images/ova/esxi/esxi-schritt1.png)

3. **Select the OVA & name the VM**
   Enter a **name** for the VM and select the downloaded **`*.ova`**.
   ![](images/ova/esxi/esxi-schritt2.png)

4. **Select the storage location**
   Select the **target datastore** for the new VM.
   ![](images/ova/esxi/esxi-schritt3.png)

5. **Adjust the deployment options**
   Disable **"Power on automatically"** so that fine adjustments are still possible before the first start.
   ![](images/ova/esxi/esxi-schritt4.png)

6. **Review & start the import**
   Review the summary and start the import.
   ![](images/ova/esxi/esxi-schritt5.png)

7. **Edit the configuration (after the import)**
   Open **"Edit"** in the VM settings:
   - **Assign a USB radio module (optional):** Under **"Add other device"**, select your **`HmIP-RFUSB`**, **`HB-RF-USB-2`** or similar and **pass it through** to the VM.
   - **Adjust the virtual disk size:** Enlarge the capacity of the virtual disk (recommended **8 GB**) so that `/usr/local` has sufficient space.
   ![](images/ova/esxi/esxi-schritt6.png)

8. **First start**
   Start the VM. You should see the startup in the **virtual console**. After a successful start, OpenCCU obtains an IP address; open the WebUI at **`http://openccu/`** (or via the **IP address** assigned via DHCP). Afterwards, the [first steps after installation](en.Installation#first-steps-after-installation) help with the further setup.

## Updates

Updates are performed via the [update function of the WebUI](en.Administration#firmware-updateupgrade) or manually with the `*-ova.zip` archive.

## Uninstallation

Information on uninstallation can be found under [Uninstallation](Deinstallation) _(DE)_.
