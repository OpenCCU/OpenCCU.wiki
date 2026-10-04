<img src="images/ova/proxmox/proxmox-schritt0.png" width="400px" align="right">

If you use [Proxmox Virtual Environment (VE)](https://www.proxmox.com/en/proxmox-ve) as your virtualization environment, you can perform a basic installation of a virtual OpenCCU with the following steps. It can be set up either as a full QEMU/KVM-based virtual machine (VM) or as a lightweight LXC container (CT). The installation can be performed either semi-automatically via an installation script or completely manually.

A [standard Proxmox VE installation](https://www.proxmox.com/en/proxmox-virtual-environment/get-started) on x86_64 hardware (e.g. Intel NUC) is supported as the host. In addition, the installation script can also be used on ARM-based Proxmox VE systems (e.g. a Raspberry Pi 5 running an ARM port of Proxmox VE). In this case, the UEFI-based [Generic aarch64](en.Installation-Generic-x86_64) image is automatically used for a VM instead of the `*.ova`.

## Requirements

* A working Proxmox VE system with an **internet connection** (for the script-based installation).
* For the virtual machine or container: 2 CPU cores, 2 GB of RAM and a virtual disk with at least 6 GB (recommended: 8 GB).
* A [supported radio module](en.Introduction#requirements) connected via USB (e.g. `HmIP-RFUSB`, `HB-RF-USB-2`), via the network (`HB-RF-ETH`) or – for a container on ARM hardware with a GPIO interface – directly via GPIO (`RPI-RF-MOD`).

## Installation

To run OpenCCU as a virtual machine (VM) or as a container (CT/LXC) within a Proxmox VE system, proceed as follows within an already running Proxmox VE environment. Please note that the Proxmox VE host must have a working internet connection, since the installation script and the image file are downloaded automatically:

1. **Start the Proxmox shell:** After logging in to the Proxmox web interface, right-click on your Proxmox system (here: `pve`) and open the "Shell" to get to the Proxmox command line: ![](images/ova/proxmox/proxmox-schritt2.png)
2. **Run the installation command:** To start the installation, enter the following command in the Proxmox shell and confirm with Enter:
   ```bash
   wget -qO - https://openccu.de/install-proxmox.sh | bash -
   ```
   or, if you are connected via SSH as a non-root user with sudo rights:
   ```bash
   sudo sh -c "wget -qO - https://openccu.de/install-proxmox.sh | bash -"
   ```
   ![](images/ova/proxmox/proxmox-schritt2a.png)
3. **Select the virtualization type:** After a short loading time, you are first asked to select the type of virtualization (select with the space bar): ![](images/ova/proxmox/proxmox-schritt2aa.png)

   In general, virtualization as a `Full Virtual Machine` (VM) should be preferred, since no additional packages have to be installed in the Proxmox VE system itself to be able to use the radio modules required for OpenCCU (e.g. `HmIP-RFUSB`). If, on the other hand, you want to run OpenCCU as a lightweight container (`Lightweight LXC Container`), e.g. to access local interfaces (GPIO, UART, etc.) of the host system more directly, continue with the guide under [Installation as CT / LXC](#installation-as-ct--lxc).

### Installation as VM / OVA
If you have selected `Full Virtual Machine` as the virtualization type, go through the following further steps of the installation script one after the other:
1. **Select the version:** After a short loading time, you are asked to select a version for the installation: ![](images/ova/proxmox/proxmox-schritt2b.png)

   **:warning: Note:** When selecting the OpenCCU version to be installed, a distinction is made between `release` and `snapshot` versions. The latter are experimental development versions that may be unstable. For a productive OpenCCU environment, `release` versions should therefore be preferred.
2. **Select the storage:** In the next step, you are asked to select the storage to be used for the VM (select with the space bar): ![](images/ova/proxmox/proxmox-schritt2c.png)

   **:warning: Note:** This prompt only appears if more than one VM storage is configured in Proxmox VE.
3. **Select the disk size:** Now you are asked to enter the desired size of the virtual disk on which, among other things, all user-related configuration files and additional packages are stored: ![](images/ova/proxmox/proxmox-schritt2cc.png)

   The minimum is **6 GB**, **8 GB** is suggested. With extensive CCU add-ons (e.g. CCU-Historian), a larger value may be useful. Since this is *virtual* storage space, only the space actually used is consumed on the host system – depending on the storage type.
4. **Select the radio module:** Afterwards, select a Homematic/Homematic IP radio module that is already connected to the Proxmox host via USB (select with the space bar); it is then automatically assigned to the VM. If no radio module is connected (yet), this step can be skipped and the radio module can be assigned manually later: ![](images/ova/proxmox/proxmox-schritt2d.png)
5. **Select the VM ID:** As the last step before the actual installation, you are asked for the ID to be assigned within the Proxmox VE system. By default, the next free ID is pre-entered: ![](images/ova/proxmox/proxmox-schritt2dd.png)
6. **Installation:** After confirmation, the installation script downloads the selected version, installs it in the selected storage and connects the USB radio module to the VM: ![](images/ova/proxmox/proxmox-schritt2e.png)

This completes the basic installation of the OpenCCU VM and it appears in the Proxmox web interface. Since all basic settings have already been made, the VM can be started immediately; the startup can be followed under "Console". With the key combination `ALT`+`F2`, more detailed output of the startup can be displayed there. Afterwards, the [first steps after installation](en.Installation#first-steps-after-installation) help with the further setup.

Updates of an OpenCCU VM are performed as usual via the [update function of the WebUI](en.Administration#firmware-updateupgrade) (or manually with the `*-ova.zip` or `*-generic-aarch64.zip` archive).

### Installation as CT / LXC
If you have selected `Lightweight LXC Container` as the virtualization type in step 3, go through the following steps of the installation script one after the other:

1. **Confirm the warning:** Since additional packages have to be installed and modifications made on the Proxmox VE system itself for an installation as a container, a corresponding warning has to be confirmed first: ![](images/ova/proxmox/proxmox-schritt2aaa.png)
   **:warning: Note:** The installation of these additional packages and modifications can be undone at any time by calling the `install-proxmox.sh` script with the `uninstall` option as described in the section [Uninstallation CT / LXC](#uninstallation-ct--lxc).
2. **Install the radio module overlays:** If an ARM-based system with a GPIO interface (e.g. Raspberry Pi) is used as the Proxmox VE host on which an `RPI-RF-MOD` or `HM-MOD-RPI-PCB` is to be operated directly, you are asked next whether the required "device tree overlays" should be installed: ![](images/ova/proxmox/proxmox-schritt2aaaa.png)
   **:warning: Note:** This step is **only** necessary if one of the two GPIO-based radio modules (`RPI-RF-MOD`, `HM-MOD-RPI-PCB`) is to be operated directly on the GPIO interface of the ARM system. For a USB-based (`HmIP-RFUSB`, `HB-RF-USB-2`, etc.) or network-based connection (`HB-RF-ETH`), select "No" here.
3. **Select the version:** Afterwards, after a short loading time, select the OpenCCU version for the installation of the container: ![](images/ova/proxmox/proxmox-schritt2b.png)

   **:warning: Note:** When selecting the OpenCCU version to be installed, a distinction is made between `release` and `snapshot` versions. The latter are experimental development versions that may be unstable. For a productive OpenCCU environment, `release` versions should therefore be preferred.
4. **Select the storage:** In the next step, you are asked to select the storage to be used for the container (select with the space bar): ![](images/ova/proxmox/proxmox-schritt2c.png)

   **:warning: Note:** This prompt only appears if more than one CT storage is configured in Proxmox VE.
5. **Select the disk size:** Now you are asked to enter the desired size of the virtual storage on which all user-related configuration files and additional packages are stored during operation: ![](images/ova/proxmox/proxmox-schritt2cc.png)

   The minimum is **6 GB**, **8 GB** is suggested. With extensive CCU add-ons (e.g. CCU-Historian), a larger value may be useful. Since this is *virtual* storage space, only the space actually used is consumed on the host system – depending on the storage type.
6. **Select the VM ID:** As the last step before the actual installation, you are asked for the ID to be assigned within the Proxmox VE system. By default, the next free ID is pre-entered: ![](images/ova/proxmox/proxmox-schritt2dd.png)
7. **Installation:** After confirmation, the installation script downloads the selected version, installs it in the selected storage and sets up the container: ![](images/ova/proxmox/proxmox-schritt2ee.png)

This completes the basic installation of the OpenCCU container and it appears in the Proxmox web interface. Since all basic settings have already been made, the container can be started immediately; the startup can be followed under "Console". Radio modules or adapters such as `HmIP-RFUSB` or `HB-RF-USB-2` are detected as soon as they are plugged into the Proxmox VE host. When using an `RPI-RF-MOD` or `HM-MOD-RPI-PCB` directly on the GPIO interface, a restart of the Proxmox VE system may be required first. Afterwards, the [first steps after installation](en.Installation#first-steps-after-installation) help with the further setup.

> [!NOTE]
> When configuring the OpenCCU container later, please note that all network settings (IP address, gateway, hostname, DNS servers, etc.) must be made via the OpenCCU WebUI. Changes made via the Proxmox web interface or `pct set …` are **not** applied, since Proxmox can only apply them for standard Linux systems (Debian, Ubuntu, etc.) when the container starts, but not for OpenCCU containers (`ostype: unmanaged`).

### Update CT / LXC

If OpenCCU is already running as a container within Proxmox VE, an update to a new or different version can be performed with the following steps:

1. **Shut down the CT:** First, properly shut down the OpenCCU container – either via the Proxmox web interface or with the command `pct shutdown <VMID>`.
2. **Create a backup:** To be able to return to the old version immediately in case of a problem, create a current backup via the Proxmox web interface under `Backup → Backup now`.
3. **Run the update script:** In a Proxmox shell, run the `install-proxmox.sh` script with the `update` parameter:
   ```bash
   wget -qO - https://openccu.de/install-proxmox.sh | bash -s update
   ```
   or, if you are connected via SSH as a non-root user with sudo rights:
   ```bash
   sudo sh -c "wget -qO - https://openccu.de/install-proxmox.sh | bash -s update"
   ```
   ![](images/ova/proxmox/proxmox-schritt12.png)
4. **Select the container:** After a short loading time, all OpenCCU containers are listed, from which the container to be updated is selected: ![](images/ova/proxmox/proxmox-schritt13.png)
5. **Select the target version:** Afterwards, a list of available versions is shown, from which the desired target version is selected: ![](images/ova/proxmox/proxmox-schritt14.png)

   **:warning: Note:** When selecting the OpenCCU version to be installed, a distinction is made between `release` and `snapshot` versions. The latter are experimental development versions that may be unstable. For a productive OpenCCU environment, `release` versions should therefore be preferred.
6. **Confirm the update:** Before the update is actually performed, you have to confirm that the update should be performed and that a backup has been created beforehand: ![](images/ova/proxmox/proxmox-schritt15.png)
7. **Perform the update:** After confirmation, the update is performed; the output in the Proxmox shell informs about its progress and success: ![](images/ova/proxmox/proxmox-schritt16.png)

If the update script has run without errors, the container can be started again either via the Proxmox web interface or with `pct start <VMID>`. With `pct console <VMID>`, the startup can be followed directly to detect any errors.

### Uninstallation CT / LXC

When installing an OpenCCU container, additional packages are installed and modifications made on the Proxmox VE system so that the container can access the connected Homematic radio hardware (`RPI-RF-MOD`, etc.). If you later want to move away from a container-based installation, these changes can be undone as follows:

1. **Run the uninstallation:** Execute the following command in a Proxmox shell:
   ```bash
   wget -qO - https://openccu.de/install-proxmox.sh | bash -s uninstall
   ```
   or, if you are connected via SSH as a non-root user with sudo rights:
   ```bash
   sudo sh -c "wget -qO - https://openccu.de/install-proxmox.sh | bash -s uninstall"
   ```
2. **Confirm the uninstallation:** The script first asks for confirmation of the uninstallation: ![](images/ova/proxmox/proxmox-schritt10.png)
3. **Perform the uninstallation:** After confirmation, all additional packages and modifications required for running an OpenCCU container are removed from the Proxmox VE system: ![](images/ova/proxmox/proxmox-schritt11.png)
   **:warning: Note:** If error messages occur during the uninstallation, the script can safely be run several times in a row, since it checks before each step whether the respective component still exists.

After the uninstallation has completed, a restart of the Proxmox VE host should be planned so that none of the removed components remain active. Before that, dependencies that are no longer needed can be removed with `apt autoremove`. The container itself is removed via the Proxmox web interface or with `pct destroy <VMID>`.

## Alternative/Manual Installation (x86_64)

If you want to install the OpenCCU VM manually in an x86-based Proxmox VE environment, or if the automatic installation does not work, e.g. due to firewall restrictions in the local network, you can also proceed as follows:

1. **Download:** For Proxmox VE, the `*.ova` file is used for the installation, which can be downloaded from [Releases](https://github.com/OpenCCU/OpenCCU/releases/latest). The `*-ova.zip` file is only required for later WebUI-based updates of the virtual machine.

   > [!TIP]
   > Since **Proxmox VE 8.2**, an `*.ova` file can alternatively also be imported directly via the Proxmox web interface: upload the file to a storage with the content type "Import" and create a new VM there via "Import". Then continue with step 6.
2. **Copy the `*.ova` file to the Proxmox host:** Copy the `*.ova` file to the Proxmox host, e.g. via SCP, so that it can be imported from there: ![](images/ova/proxmox/proxmox-schritt1.png)
3. **Start the Proxmox shell:** After logging in to the Proxmox web interface, right-click on "pve" and open the "Shell": ![](images/ova/proxmox/proxmox-schritt2.png)
4. **Extract the `*.ova`:** Since Proxmox cannot process `*.ova` files directly on the command line, the file is extracted first. This creates the files `OpenCCU.ovf`, `OpenCCU.vmdk` and `OpenCCU.mf`:
   ```bash
   tar xvf OpenCCU-X.XX.XX.YYYYMMDD.ova
   ```
   ![](images/ova/proxmox/proxmox-schritt3.png)
5. **Import the `*.ovf` file:** The `qm importovf` command automatically creates a virtual machine from the `*.ovf` and the corresponding `*.vmdk` file. Replace `<VMID>` with a free ID (see the machine list) and `<STORAGE>` with the desired storage (e.g. `local-lvm`):
   ```bash
   qm importovf <VMID> OpenCCU.ovf <STORAGE>
   ```
   ![](images/ova/proxmox/proxmox-schritt4.png)
6. **Enlarge the disk:** The new OpenCCU VM now appears in the Proxmox web interface. Under "Hardware", select the created disk, enlarge the virtual disk via "Resize Disk" and enter the desired size (recommended: 8 GB in total): ![](images/ova/proxmox/proxmox-schritt5.png)
7. **Add the USB device:** To add the USB radio module, click "Add" under "Hardware" and add the desired USB device connected to the Proxmox host: ![](images/ova/proxmox/proxmox-schritt6.png)
8. **Add a network card:** Now add a network card with the model "VirtIO": ![](images/ova/proxmox/proxmox-schritt7.png)
9. **Check the settings:** Afterwards, check the VM settings under "Hardware". The SCSI controller should be set to `VirtIO SCSI single` and the options `iothread=1` as well as (with an SSD) `discard=on` should be enabled for the virtual disk: ![](images/ova/proxmox/proxmox-schritt8.png) Under "Options", make sure that `Linux 6.x - 2.6 Kernel` is selected as the "OS Type" and that "Use tablet for pointer" is set to `No`: ![](images/ova/proxmox/proxmox-schritt8a.png)
10. **Enable the guest agent:** So that the QEMU guest agent integrated in OpenCCU is detected, enable the "QEMU Guest Agent" under "Options": ![](images/ova/proxmox/proxmox-schritt9.png)
11. **First start:** Now the virtual OpenCCU can be started for the first time. The startup can be seen in the virtual console. Afterwards, OpenCCU reports with the IP address obtained via DHCP and the WebUI is accessible at `http://openccu/` or this IP address. Afterwards, the [first steps after installation](en.Installation#first-steps-after-installation) help with the further setup.

## Uninstallation

An OpenCCU VM or container is removed via the Proxmox web interface ("More → Remove") or with `qm destroy <VMID>` (VM) or `pct destroy <VMID>` (container). If a container was used, the modifications made on the Proxmox host for it can be undone as described under [Uninstallation CT / LXC](#uninstallation-ct--lxc).
