## Firmware Update/Upgrade

### Firmware Update via the WebUI

**Important:** Create a [backup](#backup--restore) before **every** update/upgrade and store it safely.

A regular firmware update/upgrade is performed analogously to CCU2/CCU3 as follows:

1. Log in to the existing OpenCCU installation in the WebUI and create a backup of the current configuration under **Settings → System Control → Security → Create Backup**. Store the downloaded `*.sbk` file safely.
2. Under **Settings → System Control → Central Maintenance → Download**, go to the **[Download page](https://github.com/OpenCCU/OpenCCU/releases/latest)** and download the **appropriate** update file for your platform.<br>
   **Caution:** Be sure to select the correct file for your target platform.
3. Under **Settings → System Control → Central Maintenance → Select Downloaded Software**, select the **ZIP file** and then **Upload**.<br>
   **Important:** Upload the ***.zip* file – **not** an extracted archive.
4. Depending on your network connection, the upload may take **10–60 minutes**.<br>
   **Important:** Do **not** close or reload your browser/tab during this time.
5. After the upload is complete, initiate the update by clicking **Start Update**. The process may take several minutes and may require **multiple restarts**. If necessary, refresh the WebUI after a few minutes; a firmware update status page will appear, or a prompt to wait for a restart.
6. After a successful update, the WebUI login will reappear. An additional indicator of a booted system (for Raspberry Pi/Tinker Board) is the green board LED, which pulses in heartbeat mode. For NUC/OVA, checking the console may help.

If you experience display or functional problems in the web UI after the update, please clear your browser cache.

### Procedure in case of a failed update/upgrade

If an update/upgrade unexpectedly fails, it can be performed via the recovery system. To do this, go to **Settings → Control Panel → Central Maintenance → Restart** in Recovery Mode and initiate a restart. The recovery web UI will then be accessible, allowing you to perform administrative actions, including firmware updates.

If this method also fails, a **reinstallation** (e.g., with a new SD card for the Raspberry Pi/Tinker Board, or with a new VM for OVA) according to **[Installation](Installation)** is always an option. Afterwards, the previously saved backup can be restored via **Settings → System Control → Security → Backup**.

## Backup & Restore

A backup contains all usage/configuration data of the OpenCCU (programs, settings, etc.) **including** installed CCU add-ons. Restoring a backup allows you to quickly return to a working state.

**Note:** Create backups **regularly** – at least **before and after major changes** and **before every update**.

### Backup

#### Manual Backup via the WebUI

1. Log in to the WebUI.
2. Navigate to **Settings → System Control → Security**.
3. Select **Create Backup**.<br>
   Depending on the size and hardware, the backup process takes anywhere from a few seconds to several minutes. During this time, **do not leave** the web interface or the tab.
4. Once complete, the browser will offer the file for download – then **archive it securely**.

#### Manual Backup via Command Line (SSH)

Prerequisite: A **USB storage device** (supported file system) is plugged in **or** an external storage device (e.g., NAS via NFS/CIFS) is mounted.

1. Enable SSH in the web interface under **Settings → Control Panel → Security** and set a password.
2. Log in as user `root` via SSH or locally at the console.
3. Create the backup to a target directory using the following command:
   ```
   /bin/createBackup.sh <BACKUPDIR>
   ```
   Replace `<BACKUPDIR>` with, for example, `/mnt/usb0`.

### Automatic Backup (CronBackup)

Normally, OpenCCU creates an automatic configuration and data backup **every night at 00:07** and saves it to a predefined backup directory, depending on the system used (hardware or virtualization) and the availability of the necessary storage medium. If this is not desired, this function can be deactivated via **Settings -> System Control -> Advanced Settings -> Automatic Backups**. Furthermore, an alternative backup directory and the maximum number of backups to be stored in this path can be defined under **Advanced Settings**. This backup directory can also be a network drive, such as a NAS system connected via NFS or CIFS protocol, or similar.

#### On a connected USB drive

If a USB storage device with a supported file system (FAT32, NTFS, ext4, F2FS) is permanently connected to the hardware system (e.g., Raspberry Pi, CCU3, etc.) on which OpenCCU is running exclusively, OpenCCU will automatically create a backup and store it there.

#### Home Assistant Add-on (/backup/openccu)

If OpenCCU is run as a Home Assistant add-on, the automatic configuration backups are stored within Home Assistant under its pre-configured backup path (internally: `/backup/openccu`).

To access OpenCCU configuration backups created within HomeAssistant, proceed as follows:

1. Install the **Advanced SSH & Web Terminal Add-on**
   To download the configuration backup from your HomeAssistant control unit via SCP or SFTP, you must first install the "Advanced SSH & Web Terminal" add-on from the HomeAssistant Community Add-ons store:
   ![](images/ha/ha-addon-backup-step0.png)
2. **Enable SCP/SFTP**<br>
   To download the configuration backup files (`*.sbk`) from HomeAssistant via SCP or SFTP, you must change the username to `root`, assign a password, and enable the `sftp` option in the add-on:
   ![](images/ha/ha-addon-backup-step1.png)
3. **Downloading an .sbk Backup with an SCP/SFTP Client**
   After enabling SCP/SFTP access in the SSH add-on, you can connect to the Home Assistant host using a suitable SCP/SFTP client and download the `*.sbk` file from another system, for example, using the `scp` command:
   ![](images/ha/ha-addon-backup-step2.png)

## Restore

#### Restore via the WebUI

1. Log in to the WebUI.
2. Navigate to **Settings → Control Panel → Security**.
3. In the **Backup Management** section, use **Browse** to select the desired backup file.
4. Click **Restore Backup** to start the process; the transfer may take a moment.
   **Note:** If a custom **security key** has been assigned, it must be entered.
5. **Restore System Backup** triggers a restart and applies the backup.

### Restore via Command Line (SSH)

The backup file must first be copied to the OpenCCU via **SCP** or be located on a **connected/mounted storage device** (e.g., USB stick, NFS share).

1. Log in via SSH as the user `root`.
2. Start the restore:
   ```
   /bin/restoreBackup.sh <PATH_TO_BACKUP>
   ```
   Example:
   `/bin/restoreBackup.sh /mnt/usb0/OpenCCU-3.51.6.20200621-2020-07-22-0110.sbk`
3. After a successful restore, restart with `reboot`.

OpenCCU will then restart and apply the selected backup.

## CCU add-ons / additional software

The following CCU add-on packages are fully or partially compatible with the various OpenCCU hardware variants:

| Add-on | min.<br/>Version | CCU3/ELV-Charly<br/>Raspberry Pi/Tinker Board | Virtual/OVA<br/>Intel NUC | Note |
| --- | :---: | :---: | :---: | :--- |
| [CUxD](https://github.com/jens-maus/cuxd/releases/latest) | 2.3.3 | :heavy_check_mark: | :heavy_check_mark: | Special version for x86 (Intel NUC & virtual) |
| [XML-API](https://github.com/jens-maus/XML-API/releases/latest) | 1.2.0 | :heavy_check_mark: | :heavy_check_mark: | |
| [hm_pdetect](https://github.com/jens-maus/hm_pdetect/releases/latest) | 1.7 | :heavy_check_mark: | :heavy_check_mark: | |
| [E‑Mail Add‑on](https://github.com/jens-maus/hm_email/releases/latest) | 1.6.8c | :heavy_check_mark: | :heavy_check_mark: | |
| [CUxD‑Highcharts](https://github.com/homematic-community/CUxD-Highcharts/releases/latest) | 1.4.5 | :heavy_check_mark: | :heavy_check_mark: | |
| [HQ‑WebUI](https://github.com/homematic-community/hq-webui/releases/latest) | 2.5.7 | :heavy_check_mark: | :heavy_check_mark: | |
| [DB‑Access](https://github.com/jens-maus/dbaccess/releases/latest) | 2.0b4 | :heavy_check_mark: | :heavy_check_mark: | |
| [QuickAccess](https://github.com/jens-maus/quickaccess/releases/latest) | 2.1b3 | :heavy_check_mark: | :heavy_check_mark: | |
| [Script‑Parser](https://github.com/litti/scriptparser/releases/latest) | 1.8 | :heavy_check_mark: | :heavy_check_mark: | |
| [WebMatic](https://github.com/ldittmar81/webmatic/releases/latest) | 2.2.3 | :heavy_check_mark: | :heavy_check_mark: | |
| [Sonos‑Player](https://github.com/jens-maus/hm-sonos/releases/latest) | 2.7 | :heavy_check_mark: | :heavy_check_mark: | |
| [hm2mqtt](https://github.com/owagner/hm2mqtt/releases/latest) | 0.18d | :heavy_check_mark: | :heavy_check_mark: | |
| [CCU‑Historian](https://github.com/mdzio/ccu-historian/releases/latest) | 2.4.0 | :heavy_check_mark: | :heavy_check_mark: | |
| [Philips Hue Add‑on](https://github.com/j-a-n/homematic-addon-hue) | 2.1.13 | :heavy_check_mark: | :heavy_check_mark: | |
| [Velux Add‑on](https://github.com/j-a-n/homematic-addon-velux) | 0.9.15 | :heavy_check_mark: | :heavy_check_mark: | |
| [LGTV Add‑on](https://github.com/j-a-n/homematic-addon-lgtv) | 0.8.12 | :heavy_check_mark: | :heavy_check_mark: | |
| [homeputer CL Studio](http://www.cl-control.de/software-downloads.html) | ? | :heavy_check_mark: | :heavy_exclamation_mark: | |
| [Print / ProgramsPrint](https://github.com/litti/hm-print/releases/latest) | 2.1 | :heavy_check_mark: | :heavy_check_mark: | |
| [Check‑MK](https://github.com/alexreinert/homematic_check_mk) | 1.3.0 | :heavy_check_mark: | :heavy_check_mark: | [Check‑MK](https://checkmk.de/)‑Agent plugin for monitoring OpenCCU |
| [hm‑tools](https://github.com/fhetty/hm-tools/releases/latest) | 0.5.0 | :heavy_check_mark: | :heavy_check_mark: | |
| [JP‑HB‑Devices](https://github.com/jp112sdl/JP-HB-Devices-addon/releases/latest) | – | :heavy_check_mark: | :heavy_check_mark: | |
| [HB‑UW‑Sen‑THPL Universal Sensor](https://github.com/jp112sdl/Wettersensor/tree/master/Contrib/CCURM) | – | :heavy_check_mark: | :heavy_check_mark: | |
| [HB‑TM‑Devices](https://github.com/TomMajor/SmartHome/tree/master/HB-TM-Devices-AddOn) | – | :heavy_check_mark: | :heavy_check_mark: | |
| [RedMatic](https://github.com/rdmtc/RedMatic/releases/latest) | 7.1.1 | :heavy_check_mark: | :heavy_check_mark: | OVA/Intel‑NUC compatible from 3.53.34.20201121 |
| [Redis Add‑on](https://github.com/hobbyquaker/ccu-addon-redis) | 3.2.11+0 | :heavy_check_mark: | :heavy_exclamation_mark: | |
| [CCU‑Jack](https://github.com/mdzio/ccu-jack/releases/latest) | – | :heavy_check_mark: | :heavy_check_mark: | One installation package per platform |
| [Mosquitto](https://github.com/hobbyquaker/ccu-addon-mosquitto/releases/latest) | 1.5.8+2 | :heavy_check_mark: | :heavy_exclamation_mark: | |
| [HomeMatic Virtual Interface](https://github.com/thkl/Homematic-Virtual-Interface) | – | :heavy_check_mark: | :heavy_exclamation_mark: | |
| [ioBroker Add‑on](https://github.com/zautrix/hm-iobroker) | – | :heavy_check_mark: | :heavy_exclamation_mark: | |
| [HAP-HomeMatic](https://github.com/thkl/hap-homematic) | 0.0.11 | :heavy_check_mark: | ? | |
| [hm-watchdog](https://github.com/jens-maus/hm-watchdog) | – | :heavy_exclamation_mark: | :heavy_exclamation_mark: | Functionality integrated into OpenCCU |

## Status LED Function

Depending on the hardware (Raspberry Pi, Tinker Board, ODROID, etc.), OpenCCU uses the **board LEDs** for status indicators, provided OpenCCU is installed directly on the board.

**During Startup/Shutdown**
- **Green LED:** flashes when accessing the SD card or other storage device.
- **Red LED:** flashes at regular intervals → System is in **administrative mode**.

**During Regular Operation (System Booted)**
- **Green LED:** **Heartbeat Mode** – Pulse rate increases with CPU load, reaching continuous illumination at 100% load.
- **Red LED:** Flashes when accessing the SD card or other storage medium.

**After a proper shutdown**
- **Green LED:** Flashes at regular intervals.
- **Red LED:** shines continuously → System can be safely disconnected from power.

**Recovery system started correctly**
- **Green LED:** Flashes when accessing storage medium.
- **Green LED:** Heartbeat Mode (load indicator).

Additionally, some **radio modules** (e.g., RPI-RF-MOD, HomeMatic LAN Gateway) have LEDs with device-specific status indicators.

### RPI-RF-MOD – LED Status Codes

| LED Pattern | Trigger | Meaning |
| --- | --- | --- |
| Solid **yellow** | - | Control unit starting |
| **Blue** slow flashing | No internet & no IP address, but network link present | Establishing network connection |
| **Yellow** fast flashing | No internet, no IP address, no network link | No connection to network/router |
| Solid **blue** | -- | Standard operation, network connection present |
| **Blue** fast flashing | No internet connection (IP address & link present) | Internet not reachable |
| Solid **red** | Service missing (`eq3configd`, `ReGaHss`, `ssdpd`, `HMIPServer`, `multimacd`, `rfd`) | System not ready |
| **Blue/Yellow** alternating | Internet available + service message | WebUI service message (including disabled ones) or device firmware update available |
| **Blue/Red** alternating | Internet available + alarm message | WebUI alarm message available |
| **Magenta** solid | – | Recovery system successfully started |
| **Magenta** slowly flashing | – | Recovery system starting |
| **Magenta** rapidly flashing | – | Recovery system started, firmware update in progress |
