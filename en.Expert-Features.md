In addition to the standard functions that can be configured via the normal web interface (WebUI), OpenCCU provides further **"expert features"**. These are additional functionalities that are usually enabled/disabled **via the command line** (SSH) or via configuration files and are **deliberately not** available as switches in the WebUI – sometimes for good reasons. Many options that used to be available only via the command line can now conveniently be switched under **Settings → Control panel → [Advanced settings](en.WebUI-Usage#advanced-settings)**.

Please use these functions with **care**; depending on the environment, they may have a **negative** impact on stability and availability. For SSH access, SSH must first be enabled in the WebUI under **Settings → Control panel → Security**.

## WLAN/WiFi Usage

Contrary to the default setting of connecting OpenCCU exclusively via Ethernet/LAN, the central unit can in principle also be connected to the home network via **WLAN/Wi-Fi**.

**Warning:** This operating mode is **not recommended**, since WLAN usually does not achieve the stability of a wired connection and access problems or failures of external queries may occur. WLAN should only be used if **no wired alternative** is possible.

OpenCCU supports the following **tested** WLAN hardware:
* Onboard WLAN of the **Raspberry Pi 5**, **Raspberry Pi 4/400**, **Raspberry Pi 3** or **Raspberry Pi Zero 2 W**
* [Edimax EW-7612UAN V2 – RTL81xx-based USB WiFi stick](https://www.edimax.com/edimax/merchandise/merchandise_detail/data/edimax/in/wireless_adapters_n300/ew-7612uan_v2/)
* [ThePiHut – RT2xx-based USB WiFi stick](https://thepihut.com/products/usb-wifi-adapter-for-the-raspberry-pi)

Other WLAN adapters have **not** been tested and may cause problems.

**Note:** **Parallel operation** of **LAN** and **WLAN** is not possible. The **Ethernet cable** must be **unplugged** during startup so that WLAN is initialized as the preferred network at all.

### Setting up a WLAN/WiFi Connection

If OpenCCU should use an existing WLAN/Wi-Fi instead of LAN, connect the installation medium used (e.g. the **SD card**) to a PC and create a file **`SetupWIFI`** (case-sensitive, **no** file extension) with **exactly two lines** on the **FAT32 boot partition**:

```
SSID
WLAN-password
```

Line 1 contains the **SSID**, line 2 the **pre-shared key** (WLAN password). At the next start (without Ethernet cable), OpenCCU automatically detects the file, creates the file **`/etc/config/wpa_supplicant.conf`** with the WLAN credentials from it and tries to establish a connection to the specified WLAN. For security reasons, the `SetupWIFI` file is then deleted automatically.

Alternatively, this is also possible on an **already running** system: create the `SetupWIFI` file under **`/etc/config`** and then **restart**.

## Bluetooth Usage

OpenCCU includes the **BlueZ** Bluetooth stack, so that e.g. the **onboard Bluetooth** of a Raspberry Pi or a USB Bluetooth stick can be used (e.g. by CCU add-ons). Bluetooth is **disabled** by default. To enable it via SSH, create the following file and restart OpenCCU:

```sh
touch /etc/config/enableBluetooth
reboot
```

On the Raspberry Pi 3/4, the onboard Bluetooth is connected via the **mini UART**, since the main UART is required for a GPIO radio module (`RPI-RF-MOD`, `HM-MOD-RPI-PCB`). To disable it, delete the file again (`rm -f /etc/config/enableBluetooth`) and restart.

## LAN Gateway Mode

OpenCCU can also be operated as a pure **BidCos LAN gateway** and connected to a **CCU** or another **OpenCCU** to extend the **range** for **BidCos-RF (HomeMatic)** devices – analogous to the `HM-LGW-O-TW-W-EU`. Due to technical limitations of the LAN gateway protocol, **no range extension** is possible for **Homematic IP (HmIP)**. The LAN gateway mode works with `HM-MOD-RPI-PCB`, `RPI-RF-MOD` and `HmIP-RFUSB` (the latter two since version 3.67.10.20230114).

Anyone who wants to extend the range of **HmIP** has to do this via devices/means intended for this purpose (e.g. **"range-extending"** actuators such as the `HmIP-PSM` or via an [`HmIP-HAP`](en.Tips#homematicip-accesspoint-hmip-hap-as-hmip-gateway) paired with OpenCCU).

### Notes
* LAN gateway mode **only** applies to **BidCos-RF** (classic "HomeMatic"); **Homematic IP** is **not** supported.
* A LAN gateway should **always be connected via cable**; WLAN operation may lead to connection problems.
* As with the original LAN gateway (`HM-LGW-O-TW-W-EU`), **no WebUI** is started when OpenCCU runs in LAN gateway mode.

### Setup
1. In the WebUI, open the **firewall** for the *Homematic XML-RPC API* (`Settings → Control panel → Configure firewall`).
2. Enable **SSH access** in the WebUI (`Settings → Control panel → Security → SSH`).
3. Log in via SSH as user `root` and run the following command:
   ```
   touch /usr/local/HMLGW
   ```
4. **Restart** OpenCCU (e.g. with `reboot`).

After the restart, OpenCCU boots normally, but shows **`LAN-Gateway Mode (IP: <IP address>, Serial: <serial number>)`** in the version line of the startup screen. This IP address and serial number can then be entered in the **LAN gateway configuration** of the "main CCU/OpenCCU".

### Return to Non-LAN-Gateway Mode
To run OpenCCU in **normal mode** again, delete the file **`/usr/local/HMLGW`** and restart. Alternatively, log in locally (e.g. monitor+keyboard, `ALT+F2`, login `root`) and run:
```
rm -f /usr/local/HMLGW && reboot
```

## UPS Client/Server (NUT)

If you use an **uninterruptible power supply (UPS)**, OpenCCU can either be connected to a NUT server as a **NUT client** or – if supported by **[NUT](https://networkupstools.org/)** – operate a UPS **directly via USB**.

**Example: OpenCCU as NUT client** (e.g. UPS connected to a Synology NAS):

1. Enable **SSH** in the WebUI (*Settings → Control panel → Security → SSH*).
2. Log in via SSH as `root` and adjust **`/etc/config/nut/nut.conf`**:
   `MODE=netclient` (default is `none`).
3. In **`/etc/config/nut/upsmon.conf`**, **activate the `MONITOR` line** (remove the comment character `#`) and set it correctly, e.g.:
   ```
   MONITOR ups@bigserver 1 <USERNAME> <PASSWORD> secondary
   ```
   Instead of `ups@bigserver`, use e.g. `ups@<IP-ADDRESS>`. For a **Synology NAS**: username `monuser`, password `secret` (**no** user needs to be created on the NAS). In older configurations – and also in the template shipped with OpenCCU – the equivalent, deprecated term `slave` is still used instead of `secondary`.
4. Restart the NUT service:
   ```
   /etc/init.d/S51nut restart
   ```

Afterwards, the NUT daemon **`upsmon`** runs and monitors the UPS. In case of a power failure, an **alarm message** is first generated in the WebUI; in case of a longer failure, OpenCCU shuts down **properly**.

**Note:** Operation as a **NUT server** (direct USB connection) is in principle possible via the configuration under **`/etc/config/nut`**, but has not been tested extensively yet. See the **[NUT documentation](https://networkupstools.org/documentation.html)** for adapting the configuration to your own needs.

## USB Boot

With a **Raspberry Pi 3/4/5**, it is possible to run OpenCCU **completely from a USB medium** (USB stick or USB hard disk/SSD), and with the **Raspberry Pi 5** additionally from an **NVMe SSD** (e.g. via an M.2 HAT). To do so, write the `*.img` file to the **USB storage device** or the NVMe SSD **instead of** a microSD card using the same imaging tool (e.g. the [Raspberry Pi Imager](https://www.raspberrypi.com/software/)) and **connect** it to the Raspberry Pi.

**Please note:**
* The **Raspberry Pi 3 B+** and **3 A+** can boot from USB out of the box. On the **Raspberry Pi 3 B**, USB boot must first be enabled once by starting the Pi from a microSD card with the entry `program_usb_boot_mode=1` in the `config.txt` file (see the **[Raspberry Pi documentation](https://www.raspberrypi.com/documentation/computers/raspberry-pi.html#usb-mass-storage-boot)**); then remove the microSD and boot from the USB medium. With the Pi 3, **lower I/O performance** than with microSD is to be expected due to **USB 2.0**.
* The **Raspberry Pi 4/5** must have a **current bootloader firmware (EEPROM)** that supports booting from USB or NVMe (see the **[Raspberry Pi documentation](https://www.raspberrypi.com/documentation/computers/raspberry-pi.html#usb-mass-storage-boot)**). For this, the OpenCCU image contains a bootloader update (`pieeprom.upd`/`recovery.bin`) that the Raspberry Pi applies by itself during startup; a one-time start from microSD may be necessary for this.
* When starting **without** an SD card, the following entry may be necessary in the **`config.txt`** file of the boot partition to avoid warnings such as `mmc0: timeout waiting for hardware interrupt`:
  ```
  dtparam=sd_poll_once=on
  ```
* If USB boot does **not** work with the Raspberry Pi 4, this may be due to **adapter specifics** (see *Finding the VID and PID of your USB SSD* in the Raspberry Pi forum). The determined "**quirks**" can be stored in the **`cmdline.txt`** file of the boot partition.

**Further notes on USB boot:**
* Best performance: **Pi 4/5** + **SSD** via a **USB 3 → SATA adapter** (on the USB 3 port) or an **NVMe SSD** with the Pi 5.
* **ASM1053/ASM1153** adapters are recommended.
* **JMSxxx** adapters can be problematic; they may work via `cmdline.txt` "quirks".
* USB 2/3 sticks work, but bring **no advantage** and are **not recommended**.
* On the **Raspberry Pi 4**, USB 3 devices can interfere with the radio reception of a GPIO radio module (see [Known Issues](en.Support#1-low-transmitreceive-performance-of-the-radio-module)).

**Limitations of USB boot:**
In general, **only the boot USB medium** should be connected. A further USB medium is not needed, since the user data is stored on the boot medium. If a second medium is to be used nevertheless, note:
* **Pi 4/5**: boots correctly from the intended USB medium (the second medium must **not be bootable**).
* **Pi 3B(+)**: does **not boot correctly** if the second USB medium is formatted with **FAT/FAT32/NTFS**; with **F2FS**, the boot starts.

**Tweaks for USB boot:**
Due to the system, the red LED of the Raspberry Pi does not show the activity (read/write) of the boot medium with USB boot. A different LED trigger can be set:
* Only the boot medium on USB:
  ```
  echo usb-host >/sys/class/leds/PWR/trigger
  ```
* Several USB devices connected (USB board, UPS, etc.):
  ```
  echo activity >/sys/class/leds/PWR/trigger
  ```

To **set the trigger automatically** after a restart, the command can be added to the **[`rc.postlocal`](#custom-actions-during-boot)** rc script.

## Monit WatchDog Web Interface

OpenCCU integrates the software watchdog **Monit**, which automatically **restarts** crashed or unresponsive processes and monitors system states so that all CCU services run reliably (see also [WatchDog Messages](en.FAQ#watchdog-messages)).

By default, Monit works **in the background**. In addition to access via the command line (e.g. `monit summary`), a **web interface** can be enabled:

1. Log in to OpenCCU via **SSH**.
2. Create the file **`/usr/local/etc/monit.cfg`** (e.g. with `vi /usr/local/etc/monit.cfg`).
3. Example configuration **with user/password**:
   ```
   set httpd port 2812
       allow 192.168.x.x/24  # Own network or host IP(s)
       allow user:password   # Put the password in "..." if it contains special characters
   ```
   Example **with htpasswd file**:
   ```
   set httpd port 2812
       allow 192.168.x.x/24  # Own network or host IP(s)
       allow md5 /path/to/htpasswd-file
   ```
4. Let Monit reload the configuration: `monit reload`
5. Allow access to port **2812** in the **firewall** (`Settings → Control panel → Configure firewall`).

Afterwards, Monit is accessible via the following URL:
`http://<IP-of-the-CCU>:2812`

## SNMP

OpenCCU includes an **SNMP service** (Net-SNMP) that allows the central unit to be integrated into network monitoring systems (e.g. Zabbix, PRTG, LibreNMS, Checkmk).

**Activation via the WebUI:**
1. Under **Settings → Control panel → Security**, enable the **"SNMP active"** option in the **SNMP** area.
2. Enter a **username** as well as a **password** (twice) and save.

Only **SNMPv3** with **SHA** (authentication) and **AES** (encryption) is supported. The specified user is granted **read access**; the firewall is automatically opened for the SNMP service (UDP port **161**). Like all CCU services, SNMP is only accessible from local/private networks by default.

Query example from another Linux system:
```sh
snmpwalk -v3 -l authPriv -u <USER> -a SHA -A <PASSWORD> -x AES -X <PASSWORD> <IP-of-the-CCU> system
```

**Custom extensions of the SNMP configuration:**
Additional settings for the SNMP service (e.g. `sysLocation`, `sysContact` or further access rights) can be stored via SSH in the file **`/etc/config/snmp/snmpd-user.conf`** in the format of [snmpd.conf](https://net-snmp.sourceforge.io/docs/man/snmpd.conf.html). Then restart the service:
```sh
/etc/init.d/S59snmpd restart
```
The SNMP service is only started as long as SNMP is enabled in the WebUI.

## HB-RF-ETH Connection

With the [HB-RF-ETH by Alexander Reinert](https://github.com/alexreinert/PCB#hb-rf-eth) (see also **[Introduction → Requirements](en.Introduction#requirements)**), it is possible to operate a radio module (`RPI-RF-MOD` or `HM-MOD-RPI-PCB`) **remotely via the network** – e.g. for a **virtualized OpenCCU** or to place the radio module **free of interference** (away from the computer).

**Please note:**
* Operate the HB-RF-ETH exclusively via a **wired network**. **WLAN/VPN** may be unreliable due to higher latencies.
* **No more than one** radio module connected via HB-RF-ETH can ever be used. If two modules (GPIO + HB-RF-ETH) are connected, one is used for **HomeMatic (BidCos-RF)** and the other only for **Homematic IP** – **no** range extension. For more range, use a **LAN gateway** (BidCos-RF) or a **HAP** (HmIP) if necessary.
* During startup and operation, the HB-RF-ETH must be **reliably reachable**. If the connection is interrupted, the alarm message `WatchDog: hb-rf-eth-connection` is generated; a **restart** of OpenCCU may be necessary.

### Integration into OpenCCU

1. Assign a **fixed IP address** to the HB-RF-ETH (router reservation or directly in its web interface).
2. Under **Settings → Control panel → Advanced settings**, enter the IP address of the HB-RF-ETH at **IP address (HB-RF-ETH)**.
3. **Restart** OpenCCU (`reboot`) – or, if the radio module still has to be moved, **shut down** the central unit (`poweroff`), move the radio module, put the HB-RF-ETH into operation and **then** start OpenCCU.

Alternatively, the IP address can be entered via SSH in **`/etc/config/hb_rf_eth`**.

### Removing the Connection

1. Under **Settings → Control panel → Advanced settings**, **remove** the IP address of the HB-RF-ETH.
2. **Restart** OpenCCU.

## Individual Diagram/Backup Storage Path

Via **Settings → Control panel → Advanced settings → Custom Storage Path** or the file **`/etc/config/CustomStoragePath`**, the **default storage directory** for diagrams and – unless a separate backup storage path is set – the automatic backups (usually a USB stick or `/usr/local/sdcard` with USB boot, virtual machines and containers) can be changed to any **user directory** – locally or on a **mounted network drive** (e.g. NAS).

Content of **`/etc/config/CustomStoragePath`**: absolute path, e.g.
* `/mnt` (e.g. for a mounted network drive)

A **restart** is required after creating/changing it.

**Note:** Directories that are only mounted during startup (e.g. NFS, CIFS/SMB) should be mounted via **[`rc.prelocal`](#mounting-an-external-nas-nfscifs-network-drive)** so that they are subsequently available as a storage path.

## Custom Actions during Boot

To run **custom shell commands** at defined points in time when the central unit starts (e.g. mounting a NAS), so-called **rc scripts** can be created. If a script does not exist, it is **skipped**.

| #   | Script path                  | Mode           | Execution time |
|:---:|:-----------------------------|:---------------|:------------------|
| (1) | `/usr/local/etc/rc.init`     | Normal, LAN-GW | **before** the basic system initialization |
| (2) | `/usr/local/etc/rc.postinit` | Normal, LAN-GW | **after** the system initialization |
| (3) | `/usr/local/etc/rc.prelocal` | Normal         | **before** the start of the central HomeMatic services |
| (4) | `/usr/local/etc/rc.local`    | Normal         | **after** the start of all add-ons |
| (5) | `/usr/local/etc/rc.postlocal`| Normal, LAN-GW | **after** setting the LEDs, at the end of the boot process |

**Please note:**
* Each rc script is aborted after **120 seconds** at the latest so that a hanging script does not block the startup. Therefore, start longer-running actions in the background (e.g. with `&`).
* When booting in **safe mode** (see [Procedure in Case of a Failed Update/Upgrade](en.Administration#procedure-in-case-of-a-failed-updateupgrade)), the rc scripts are **skipped** so that faulty scripts cannot prevent the startup.

The scripts must start with the **shebang** (`#!/bin/sh`) and follow the **`ash`/`dash` syntax** (no **`bash` specifics**). In addition, they need **execute permissions** (`chmod a+rx <FILE>`). It is best to test scripts **interactively via SSH** first.

Below are short examples for typical use cases:

### Mounting an External NAS (NFS/CIFS) Network Drive

Mounting a CIFS share in **`/usr/local/etc/rc.prelocal`**:
```sh
#!/bin/sh
mount -t cifs -o noserverino,vers=3.11,username=USER,password=PASS //192.168.1.1/fritz.nas/test/RM_B /mnt
```

Mounting an NFS share in **`/usr/local/etc/rc.prelocal`**:
```sh
#!/bin/sh
mount -t nfs -o nolock,hard,intr,relatime 192.168.1.1:/volume1/Backup/Share /mnt
```

**Note:** `rc.prelocal` is executed **before** the start of the CCU add-ons and **before** the central services with the **network already available**. Set execute permissions, e.g.:
`chmod u+rx /usr/local/etc/rc.prelocal`

### Mounting a Local Partition (e.g. Additional USB SSD)

Mounting a prepared local partition (e.g. `/dev/sda4`) in **`/usr/local/etc/rc.postinit`**:
```sh
#!/bin/sh
mount /dev/sda4 /mnt
```

### Switching off the Onboard LEDs

The onboard LEDs of a single-board computer can be disabled or re-enabled directly via
**Settings → Control panel → Advanced settings → LED use (Onboard)** (see [Status LED Function](en.Administration#status-led-function)).

## Custom Actions during Shutdown

Custom shell commands can also be run during **shutdown**. If the script is missing, it is skipped.

| #   | Script path                   | Mode                          | Execution time |
|:---:|:------------------------------|:------------------------------|:------------------|
| (1) | `/usr/local/etc/rc.shutdown`  | Normal, LAN-GW, safe mode     | **directly at the beginning** of the shutdown, **after** setting the LEDs |

The same requirements (shebang, `ash` syntax, execute permissions, abort after 120 seconds at the latest) apply to `rc.shutdown` as to the rc scripts during boot. In contrast to those, `rc.shutdown` is also executed in safe mode.
