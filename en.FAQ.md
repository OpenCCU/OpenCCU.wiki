## General

### Where can I find help with problems?

For problems and/or questions regarding OpenCCU or HomeMatic, it is worth first taking a look at this documentation and searching the [GitHub Discussions](https://github.com/OpenCCU/OpenCCU/discussions) or the [OpenCCU subforum](https://homematic-forum.de/forum/viewforum.php?f=65) of the HomeMatic forum (German). The vast majority of topics have already been discussed there and corresponding solutions described. How best to post your own request is described in the section [Request Help](en.Support#request-help).

### Which hardware is suitable for getting started?

OpenCCU can be run on many platforms – from the _CCU3_ or _ELV-Charly_ to single-board computers such as the Raspberry Pi up to virtual machines, containers or as a Home Assistant app. Which platform fits best mainly depends on whether a server or a Home Assistant installation is already available. An overview of all supported platforms as well as suitable radio modules can be found under [Requirements](en.Introduction#requirements).

### Can OpenCCU also be operated without a radio module?

Yes. OpenCCU can also be operated without a directly connected radio module as a purely LAN-based central unit, e.g. together with HomeMatic RF LAN gateways (`HM-LGW-O-TW-W-EU`) or HomeMatic Wired gateways (`HMW-LGW`). For Homematic IP (RF and Wired), however, an `RPI-RF-MOD` or an `HmIP-RFUSB` is always required (see [Requirements](en.Introduction#requirements)).

## Duty Cycle

### What is a duty cycle?

HomeMatic transmits in the license-free 868 MHz band. In principle, anyone can operate devices in this band. The legal regulations for this band state that each device may transmit for at most **1%** of the time within one hour, so that other participants can communicate as well. This means: each HomeMatic device has a maximum of **36 seconds of transmission time per hour**. This is a **sliding** time window – once the 36 seconds within the last hour have been used up, the device may only transmit again once older transmissions have dropped out of this time window.

The duty cycle of the HomeMatic central unit is usually the decisive one, since it typically handles most of the communication. Therefore, the duty cycle is shown on the WebUI start page for each connected radio module (internal radio module as well as LAN gateways). In addition, OpenCCU automatically creates a **DutyCycle system variable** for each radio module or LAN gateway, which can be evaluated e.g. in programs, and warns via a WebUI alarm message as soon as the duty cycle rises above **98%**. If this value reaches **100%**, the radio module may **not** transmit for the time being – actuators can then e.g. no longer be controlled and acknowledgement packets to actuators/sensors cannot be transmitted.

Many actuators and some sensors signal that they have reached their own duty cycle limit via a **red LED**.

### What to do in case of a high duty cycle?

A high duty cycle is often caused by **unfavorable programming** – for example, when programs repeatedly send switching commands to actuators even though they are already in the desired state. A search in the [HomeMatic forum](https://homematic-forum.de/) is worthwhile; the topic is discussed there in detail and numerous practical hints can be found.

Another reason can be **unfavorably configured actuators**. In particular, **energy metering actuators** can send large amounts of data to the central unit very frequently if configured incorrectly, thus greatly increasing the duty cycle.

## Carrier Sense

### What is carrier sense?

While the [duty cycle](#duty-cycle) indicates how much of its **own** transmission time a radio module has already used, the **carrier sense** (CS) describes how heavily the 868 MHz radio channel used is occupied by **other** signals in the vicinity of the radio module. Before a Homematic IP radio module transmits, it first checks whether the radio channel is free ("listen before talk"). Only if this is the case does it transmit; otherwise, the transmission is delayed. The carrier sense value is therefore essentially a measure of the **background noise** or radio interference in the 868 MHz band.

OpenCCU shows the carrier sense value on the **WebUI start page** next to the duty cycle for each radio module or access point that provides this value. These are the `RPI-RF-MOD` (also in the CCU3), the `HmIP-RFUSB` and paired `HmIP-HAP` devices. For other radio modules (e.g. `HM-MOD-RPI-PCB`, `HM-CFG-USB-2`) or HomeMatic LAN gateways, no carrier sense value is available.

### Which carrier sense values are normal?

* **0% up to a few percent:** normal state – the radio channel is largely free.
* **Permanently increased values:** indicate **radio interference** near the radio module. Commands to actuators are then delayed or not transmitted at all, even though the duty cycle is low.
* **From 80%:** OpenCCU logs a warning in the log file (see [Log Data and Log Level](en.WebUI-Usage#log-data-and-log-level)).
* **From 98%:** OpenCCU additionally generates the WebUI alarm message `WatchDog: carriersense-…`.
* **100%:** From the perspective of the radio module, the radio channel is completely occupied; it can no longer find a free point in time to transmit.

### What to do in case of a high carrier sense?

A high carrier sense value is almost always caused by an **external source of interference** and not by OpenCCU itself. Typical sources of interference are e.g. **USB 3 devices** (especially on the Raspberry Pi 4, see [Known Issues](en.Support#1-low-transmitreceive-performance-of-the-radio-module)), defective or low-quality **power supplies**, other **868 MHz radio systems** (e.g. alarm systems or radio meters) as well as defective radio devices that transmit permanently. To narrow down the cause, the following is recommended:

1. Place the radio module or antenna at another location for testing – e.g. remotely from the computer using an adapter board (`HB-RF-USB-2`, `HB-RF-ETH`).
2. Switch off nearby devices (USB devices, power supplies, routers, etc.) one after the other and observe whether the carrier sense value decreases.
3. Further hints and experiences can be found in the [GitHub Discussions](https://github.com/OpenCCU/OpenCCU/discussions) or the [OpenCCU subforum](https://homematic-forum.de/forum/viewforum.php?f=65).

## Crashes / Instabilities

### My OpenCCU regularly crashes at night or restarts automatically. What could be the cause?

Possible causes are the **"bad blocks" check** performed daily at **01:59** or the **`fstrim`** performed weekly (Saturdays at **04:00**). These checks are actually intended to warn in good time about errors of the storage medium via an alarm message. Under certain circumstances, however, merely running the check can cause OpenCCU to crash or restart.

In this case, it must be assumed that the storage medium (e.g. **SD card**) is already **defective**. Therefore, immediately **[create a backup](en.Administration#backup--restore)**, then [freshly install](en.Installation#basic-installation-hardware) OpenCCU on a **new SD card** and **[restore](en.Administration#restore)** the previously created backup. The use of high-quality **"high endurance" SD cards** or an SSD is recommended.

Both checks can be disabled if necessary under **Settings → Control panel → Advanced settings → Storage check (Bad Blocks)** or **Storage check (FSTRIM)**.

### My Homematic IP devices are no longer reachable after a power failure. What can I do?

This is a known issue that can occur if OpenCCU starts without a valid system time. Causes, prevention and remedies are described under [Known Issues](en.Support#2-homematic-ip-devices-unreachable-after-restartpower-failure).

## WatchDog Messages

### What do the alarm messages "WatchDog: …" in the WebUI mean?

OpenCCU continuously monitors important system services and system states using [Monit](en.Expert-Features#monit-watchdog-web-interface). If the monitoring detects a problem, an alarm message whose name starts with `WatchDog:` appears in the WebUI. The most important messages are:

| Message | Meaning | Remedy |
| --- | --- | --- |
| `security-portforward` | OpenCCU is reachable unprotected from the internet (e.g. due to a port forwarding in the router). | Remove the port forwarding in the router, see [Security Advice](en.Administration#security-advice). |
| `no-internet` | The internet connection has not been available for a longer period of time. | Check network/router or, if internet access is intentionally missing, [disable the monitoring](en.Tips#disabling-the-internet-connection-monitoring). |
| `lighttpd-expired-sslcert` | The HTTPS certificate of the WebUI expires in less than 30 days. | Renew your own certificate (see [WebUI Usage](en.WebUI-Usage#installing-a-certificate-of-a-private-pki)); OpenCCU automatically replaces an expired certificate with a self-generated one. |
| `dutycycle-…` | The duty cycle of a radio module or gateway is 98% or higher. | See [What to do in case of a high duty cycle?](#what-to-do-in-case-of-a-high-duty-cycle) |
| `carriersense-…` | The carrier sense of a radio module or access point is 98% or higher. | See [What to do in case of a high carrier sense?](#what-to-do-in-case-of-a-high-carrier-sense) |
| `hb-rf-eth-connection` | The connection to a configured `HB-RF-ETH` is interrupted. | Check the network connection and power supply of the `HB-RF-ETH`. |
| `low-voltage` | The single-board computer reports an insufficient supply voltage. | Use a sufficiently dimensioned power supply or a better cable. |
| `high-temp` | The CPU temperature is permanently at 80 °C or above. | Ensure better cooling or ventilation. |
| `emmc-lifetime90` / `emmc-lifetime100` | The eMMC storage has reached 90% or 100% of its estimated lifetime. | Create a backup in time and move to a new storage medium. |
| `rpi4-usb3` | On a Raspberry Pi 4 with a GPIO radio module, devices are connected to the USB 3 ports that may interfere with radio reception. | See [Known Issues](en.Support#1-low-transmitreceive-performance-of-the-radio-module). |
| `userfs-low-space` / `rootfs-low-space` | A file system is more than 95% full. | Remove data that is not needed (e.g. from CCU add-ons) or use a larger storage medium. |
| `cronbackup-failed` / `cronbackup-create` | The [automatic backup](en.Administration#automatic-backup-cronbackup) could not be created. | Check the backup directory or the connected storage device. |
| `hmip-consistency` | The weekly check found a Homematic IP device with an inconsistent registration. | Reset the affected device to factory settings as indicated in the message. |
| `unclean-shutdown` | The system was previously not shut down properly (e.g. power failure). | Always shut down the system via the WebUI; secure the power supply if necessary (UPS). |
| `…-restart` / `…-highfd` | A system service was restarted automatically or uses an unusually high amount of resources. | Usually uncritical if it occurs once; if it occurs frequently, ask in the [forum](en.Support#request-help). |

### Why does OpenCCU access google.com?

To monitor the internet connection, OpenCCU regularly checks whether `google.com` is reachable. The result is used, among other things, for the status display of the `RPI-RF-MOD` and the alarm message `WatchDog: no-internet`. This check can be disabled under **Settings → Control panel → Advanced settings → Internet Monitoring** (see also [Tips](en.Tips#disabling-the-internet-connection-monitoring)).

## Updates & Backups

### The firmware update fails. What can I do?

First check whether enough free storage space is shown on the **CCU maintenance** page. Since version 3.87.6.20260509, OpenCCU requires a 2 GB root file system, so storage media with only 4 GB (e.g. older SD cards in an ELV-Charly) are no longer sufficient; in this case, reinstall OpenCCU on a larger storage medium (at least 8 GB) and import the backup. Further information can be found under [Procedure in Case of a Failed Update/Upgrade](en.Administration#procedure-in-case-of-a-failed-updateupgrade).

### Does my Home Assistant backup also contain the OpenCCU configuration?

Only if OpenCCU is run as a **Home Assistant app**. If OpenCCU runs on a separate system and is only connected to Home Assistant via the integration, the backups must be set up directly in OpenCCU (see [Automatic Backup](en.Administration#automatic-backup-cronbackup)).

## Home Assistant

### The Home Assistant integration reports "Password is not valid" although the password is correct. What is the reason?

Certain special characters in the password of the OpenCCU user are accepted by OpenCCU, but cause problems when logging in with the **Homematic(IP) Local for OpenCCU** integration. For this, the password may only contain the characters `A-Z`, `a-z`, `0-9` and `. ! $ ( ) : ; # -`. In this case, set an appropriate password in OpenCCU and set up the integration again (see [Home Assistant Integration](en.HomeAssistant-Integration#requirements)).
