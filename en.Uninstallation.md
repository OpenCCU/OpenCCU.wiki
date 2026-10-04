Since **OpenCCU** is a self-contained operating system, it cannot be **"uninstalled"** in the classic sense. Instead, the **storage medium** on which OpenCCU was installed has to be **erased/reformatted** or replaced with the **previous/original operating system** – or, for virtual machines, containers and the Home Assistant app, the respective instance has to be removed. Before such a step, **always** create and download a **[system backup](en.Administration#backup--restore)** (`*.sbk`) – in case you want to return to OpenCCU later or want to reuse the backup on another system.

The following describes the procedure depending on the **platform** from which OpenCCU is to be removed.

## CCU3 Hardware

If you want to return from OpenCCU to the **original CCU3 firmware** of eQ-3, there are two ways:

1. **Direct downgrade**: A slightly adapted CCU3 firmware file in a current version is available for download at the following address:

   https://openccu.de/ccu3-latest-full.tgz

   This firmware file is selected in the OpenCCU WebUI under `Settings → Control panel → CCU maintenance → Choose File…` and installed via `Upload` like a normal firmware. After the following two restarts of the CCU3, the original CCU3 firmware of eQ-3 is running again.

2. **Fresh base image**: Alternatively, the complete SD card of the CCU3 can be rewritten with the original factory image of a CCU3:
   1. Create a **[system backup](en.Administration#backup--restore)** of the current OpenCCU configuration.
   2. **Shut down the CCU3**, open the case and **remove the SD card**.
   3. Download the following **CCU3 base image**:

      https://openccu.de/ccu3-3.0.16.img.zip

   4. Write the downloaded image to the SD card using a suitable **imaging tool** – e.g. the [Raspberry Pi Imager](https://www.raspberrypi.com/software/) via "Use custom".
   5. Reassemble the CCU3 and **start** it; then install the **CCU3 firmware version compatible with the current backup** in the base system.
   6. **Import the backup** created in step 1. **Important:** At the time of the import, the installed **CCU3 firmware version must be the same or newer** than the version previously used under OpenCCU.

   Afterwards, the CCU3 should start up normally again and contain the **configuration data** of the previously installed OpenCCU version.

## Single-Board Computers

To remove OpenCCU from a **single-board computer** (e.g. **ELV-Charly**, **Raspberry Pi**, **ODROID**, **ASUS Tinker Board 2/2S**), it is sufficient to remove the **storage medium** used (microSD card, eMMC module, USB stick or SSD) and **rewrite** it with another operating system – e.g. using the [Raspberry Pi Imager](https://www.raspberrypi.com/software/).

## Generic x86_64/aarch64

For an installation on a **Generic x86_64** or **Generic aarch64** system (e.g. Intel NUC), the **internal storage device** used is simply overwritten with the **desired operating system** or reinstalled for the uninstallation.

## Virtual Machine (OVA)

To "uninstall" OpenCCU in a **virtualization environment** (e.g. Proxmox VE, VMware ESXi, VirtualBox, Synology VMM), the **virtual machine** is **deleted** via the user interface of the respective virtualization environment – including the corresponding virtual disk. Under Proxmox VE, this is also possible with `qm destroy <VMID>` (see [Proxmox VE](en.Installation-Proxmox-VE#uninstallation)).

## Containers

For the container variants, modifications are made on the **host system** (kernel modules, udev rules, device tree overlays, network settings) in addition to the actual OpenCCU container. These can be removed again with the respective installation scripts:

* **Docker/OCI:** Run the `install-docker.sh` script with the `uninstall` parameter. This removes containers, networks and the host modifications; the data volume (`ccu_data`) is preserved and can be deleted with `docker volume rm ccu_data` if desired (see [Docker Container (OCI)](en.Installation-Docker-OCI#uninstallation)):
  ```sh
  wget -qO - https://openccu.de/install-docker.sh | sudo bash -s uninstall
  ```
* **LXC:** Run the `install-lxc.sh` script with the `uninstall` parameter to remove the host modifications. The container itself is then deleted with `sudo lxc-destroy <name>` (see [Linux Container (LXC)](en.Installation-LXC#uninstallation)):
  ```sh
  sudo sh -c "wget -qO - https://openccu.de/install-lxc.sh | bash -s uninstall"
  ```
* **Proxmox VE (container):** Delete the container via the Proxmox web interface or with `pct destroy <VMID>` and then undo the host modifications with `install-proxmox.sh uninstall` (see [Uninstallation CT / LXC](en.Installation-Proxmox-VE#uninstallation-ct--lxc)).
* **Kubernetes:** Remove the Helm chart with `helm uninstall openccu`; a created PersistentVolumeClaim or hostPath is preserved (see [Kubernetes/K8s](en.Installation-Kubernetes#uninstallation)).

## Home Assistant App

The **OpenCCU app** is removed via the Home Assistant user interface (app page → **Uninstall**). If the **OpenCCU HAP/DRAP-Helper** or **OpenCCU (Proxy)** apps have been installed additionally, they are removed in the same way. The automatically created configuration backups under `/backup/openccu` are preserved (see [Home Assistant App](en.Installation-HomeAssistant#uninstallation)).
