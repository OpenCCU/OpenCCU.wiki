<img src="images/ova/qemu/qemu-schritt0.png" width="250px" align="right">

With **[Unraid](https://unraid.net/)**, you can conveniently run a **virtual OpenCCU**. The following guide describes the **basic installation** of an OpenCCU VM under Unraid.

## Requirements

* An Unraid system with VM support enabled.
* For the virtual machine: 2 CPU cores, 2 GB of RAM and a virtual disk with at least 6 GB (recommended: 8 GB).
* A [supported USB or network-based radio module](en.Introduction#requirements), e.g. `HmIP-RFUSB`, `HB-RF-USB-2` or `HB-RF-ETH`.

> **Note:** For the **initial installation** under Unraid, the **`*.ova`** is used. The **`*-ova.zip`** is intended exclusively for **later WebUI-based updates** of an already installed VM.

## Installation

1. **Open a terminal**
   The setup is partly performed on the **command line**. Open a console via **SSH** **or** click the **`>_` icon** in the upper right corner of the Unraid web interface.

2. **Download the release**
   Download the latest **`*.ova`** from **[Releases](https://github.com/OpenCCU/OpenCCU/releases/latest)**.

3. **Extract the OVA**
   Unraid cannot import an OVA directly. Extract the OVA and place the files in the VM directory:
   ```sh
   mkdir -p /mnt/user/domains/OpenCCU
   cd /mnt/user/domains/OpenCCU
   tar xvf /path/to/OpenCCU-X.XX.XX.YYYYMMDD.ova
   ```
   Afterwards, the files **`OpenCCU.vmdk`**, **`OpenCCU.ovf`** and **`OpenCCU.mf`** are located in the directory.

4. **Convert VMDK → QCOW2**
   Convert the VMDK into the **QCOW2** format suitable for Unraid/QEMU:
   ```sh
   qemu-img convert -O qcow2 OpenCCU.vmdk OpenCCU.qcow2
   ```

5. **Enlarge the QCOW2**
   The virtual disk of the OVA has a size of 6 GB. Enlarge it e.g. to **8 GB** so that `/usr/local` has sufficient space:
   ```sh
   qemu-img resize OpenCCU.qcow2 8G
   ```

6. **Create the VM in the web interface**
   Open **"VMS" → "Add VM" → "Linux"** and configure the new VM as follows:
   - **Name:** `OpenCCU` (or your own name)
   - **Logical CPUs:** at least **2 cores**
   - **Initial Memory:** **2048 MB**
   - **BIOS:** **SeaBIOS**
   - **Primary vDisk Location:** **Manual** → path: **`/mnt/user/domains/OpenCCU/OpenCCU.qcow2`**
   - **Primary vDisk Bus:** **VirtIO**
   - **Machine:** **Q35-x.x**
   - **VNC Keyboard:** as desired (e.g. **German (de)**)
   - **USB Controller:** **2.0 (EHCI)**
   - **OS Install ISO:** *leave empty*

   **Pass through a USB radio module (optional):**
   Under **USB Devices**, enable the checkbox for the USB radio module used (e.g. **"Future Technology Devices International HB-RF-USB (0403:6f70)"**) to assign it to the VM.

7. **Clean up files that are no longer needed (optional)**
   After the conversion, only the **`OpenCCU.qcow2`** is needed. The other files can be deleted:
   ```sh
   rm -f OpenCCU.mf OpenCCU.ovf OpenCCU.vmdk
   ```

8. **Start & autostart**
   Start the VM. Optionally enable **autostart** (slider to the right of the VM in the list). If necessary, connect via **VNC** (via the web interface or a local VNC client).

9. **Open the WebUI**
   After a successful start, the VM obtains an IP address. Open the OpenCCU WebUI at **`http://openccu/`** or via the **IP address** assigned via DHCP. Afterwards, the [first steps after installation](en.Installation#first-steps-after-installation) help with the further setup.

## Updates

Updates are performed via the [update function of the WebUI](en.Administration#firmware-updateupgrade) or manually with the `*-ova.zip` archive.

## Uninstallation

Information on uninstallation can be found under [Uninstallation](Deinstallation) _(DE)_.
