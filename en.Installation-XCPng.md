<img src="images/ova/xen/xen-schritt0.png" width="250px" align="right">

If you use a **XenServer**-based virtualization environment such as **[XCP-ng](https://xcp-ng.org/)** and want to run **OpenCCU** on it as a virtual machine, you can perform a **basic installation** with the following step-by-step guide. Since there are various ways to deploy VMs in the Xen world, this guide focuses on using **[Xen Orchestra (XOA)](https://xen-orchestra.com/)** as the web-based administration frontend.

## Requirements

* An XCP-ng or XenServer system with Xen Orchestra.
* For the virtual machine: 2 CPU cores, 2 GB of RAM and a virtual disk with at least 6 GB (recommended: 8 GB).
* A [supported USB or network-based radio module](en.Introduction#requirements), e.g. `HmIP-RFUSB`, `HB-RF-USB-2` or `HB-RF-ETH`.

## Installation

1. **Download**
   For XCP-ng/XenServer, the **`*.ova`** is used for the **initial installation**. Download it from **[Releases](https://github.com/OpenCCU/OpenCCU/releases/latest)**.
   > **Note:** The **`*-ova.zip`** is only required for **later WebUI-based updates** of an already installed VM.

2. **Import the OVA / select settings**
   Import the **`*.ova`** via the XOA interface. During the import, you can define parameters such as **name**, **RAM**, **CPU assignment**, etc.
   ![](images/ova/xen/xen-schritt1.png)

3. **Check the imported VM**
   After the import, open the **VM settings** in XOA and check the configuration. Adjust it if necessary (e.g. network connection, autostart) and enlarge the virtual disk e.g. to **8 GB**.
   ![](images/ova/xen/xen-schritt2.png)

4. **Configure USB passthrough (optional)**
   To pass a USB radio module (e.g. an **`HB-RF-USB-2`**) directly through to the VM, the following steps are required in the **XCP-ng console**:

   4.1 **Show connected USB devices**
   ```sh
   xe pusb-list
           uuid ( RO): 20721c7a-15f1-fe8e-2236-0f824038106f
           [...]
   ```

   4.2 **Enable passthrough** (insert the UUID from 4.1)
   ```sh
   xe pusb-param-set uuid=20721c7a-15f1-fe8e-2236-0f824038106f passthrough-enabled=true
   ```

   4.3 **Determine the USB group and VM UUID**
   ```sh
   xe usb-group-list PUSB-uuids=20721c7a-15f1-fe8e-2236-0f824038106f
       uuid ( RO): fd897da8-8865-9af1-c47e-f3071522164f
       [...]
   ```
   ```sh
   xe vm-list
           uuid ( RO): 7cac1802-3a63-f855-6ffa-3884cedf1ae1
     name-label ( RW): OpenCCU
    power-state ( RO): halted
   ```

   4.4 **Assign the USB device to the VM**
   ```sh
   xe vusb-create usb-group-uuid=fd897da8-8865-9af1-c47e-f3071522164f vm-uuid=7cac1802-3a63-f855-6ffa-3884cedf1ae1
   ```

5. **Start the VM**
   Start the VM via XOA. Under **"Console"**, you should see the startup. The **Xen guest utilities** already integrated in OpenCCU ensure that XOA can display, among other things, the IP address of the VM. The WebUI is then accessible at **`http://openccu/`** (or the IP address assigned via DHCP). Afterwards, the [first steps after installation](en.Installation#first-steps-after-installation) help with the further setup.
   ![](images/ova/xen/xen-schritt0.png)

## Updates

Updates are performed via the [update function of the WebUI](en.Administration#firmware-updateupgrade) or manually with the `*-ova.zip` archive.

## Uninstallation

Information on uninstallation can be found under [Uninstallation](Deinstallation) _(DE)_.
