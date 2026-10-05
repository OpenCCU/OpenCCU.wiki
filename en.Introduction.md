_OpenCCU_ (formerly _RaspberryMatic_, see [Project History](en.Miscellaneous#project-history)) is an alternative, open-source based operating system for the cloud-free use of HomeMatic/BidCos-RF and Homematic IP hardware of the eQ-3/ELV group of companies. OpenCCU aims to make the complete functionality of a _HomeMatic CCU smart home central control unit_ available not only on the commercially available _CCU3_ and _ELV-Charly_ central units, but also on freely available single-board computers (SBC) such as the Raspberry Pi, ODROID or ASUS Tinker Board 2, on generic x86_64/aarch64 systems, as a virtual machine in modern virtualization environments (e.g. Proxmox VE, VirtualBox, VMware ESXi), as a container (Docker/OCI, LXC, Kubernetes) or as an app within Home Assistant. Furthermore, it provides improvements and bug fixes on various levels (WebUI, Linux operating system, etc.) that are not (yet) available in the original CCU3 firmware of eQ-3/ELV.

For communicating with Homematic / Homematic IP devices, OpenCCU takes advantage of the fact that, in addition to USB-based radio/communication hardware (`HmIP-RFUSB`, `HM-CFG-USB-2`), eQ-3/ELV also offers GPIO-based radio modules (`RPI-RF-MOD`, `HM-MOD-RPI-PCB`), which can be plugged directly onto the GPIO interface of an SBC and used for communicating with BidCos-RF/HomeMatic (HmRF) and/or Homematic IP (HmIP) components. In addition, these modules can also be operated via USB using suitable adapter boards such as `HB-RF-USB`/`HB-RF-USB-2` or via Ethernet/LAN (`HB-RF-ETH`), which also allows OpenCCU to be used as a virtual machine in a virtualization environment such as Proxmox VE, as a container within an existing operating system such as Raspberry Pi OS, or as an app within Home Assistant.

OpenCCU is distributed in the form of complete images (`*.zip` containing an `*.img`, or `*.ova`), which can be written to a microSD card, USB stick, SSD or eMMC using suitable tools (e.g. the [Raspberry Pi Imager](https://www.raspberrypi.com/software/), in which OpenCCU can be selected directly) or imported as a complete virtual machine. For migrating a CCU3, a dedicated firmware package (`*-ccu3.tgz`) is provided, and for container use corresponding container images (`ghcr.io/openccu/openccu`) are available. In its image/VM variant, OpenCCU follows the approach of a completely self-contained distribution and does not require any host operating system such as Raspberry Pi OS/Debian. This has a number of advantages that increase stability and performance – but also has the disadvantage that third-party software (such as ioBroker, Apache, MySQL, etc.) can only be run on the same system via the integrated "CCU add-on" system. In this respect, OpenCCU aims to be a full-fledged operating system replacement for a CCU central unit rather than extending an existing Linux system with the functionality of a CCU central unit. Only in the container variants (Docker/OCI, LXC, Kubernetes, Home Assistant) does OpenCCU run on an existing host system, which then provides, among other things, the kernel modules required for the radio modules.

## Release Variants

OpenCCU is provided in two variants:

* **OpenCCU** (_Short Term Support_, STS): released approximately monthly under [Releases](https://github.com/OpenCCU/OpenCCU/releases), always includes all new features and bug fixes, and is available for all supported platforms.
* **OpenCCU-LTS** (_Long Term Support_): released 2–3 times a year in the [homematicip/OpenCCU-LTS](https://github.com/homematicip/OpenCCU-LTS) repository, includes only selected, low-risk changes and is aimed at users of a _CCU3_ or _ELV-Charly_ who prefer updates that are as conservative as possible.

Since version 3.89.9, OpenCCU obtains the CCU base components (e.g. ReGaHss, HMIPServer, rfd, hs485d and the WebUI) from [OpenCCU-Base](https://github.com/OpenCCU/OpenCCU-Base), the official fork of [homematicip/OpenCCU-Base](https://github.com/homematicip/OpenCCU-Base), into which the manufacturer eQ-3 incorporates its updates. Essential parts such as rfd, hs485d or the WebUI are thus available as source code; ReGaHss and HMIPServer continue to be taken over unchanged from eQ-3 as binaries.

## Requirements

OpenCCU can be installed on the following commercially available complete hardware (computer + HomeMatic communication module):

* [CCU3](en.Installation-CCU3)
* [ELV-Charly](en.Installation-ELV-Charly)

or on the following self-assembled SBC/communication hardware or in the following virtualization environments:

1. Hardware/virtualization environment:
    * _Hardware_:
      * [Raspberry Pi](en.Installation-RaspberryPi) – Raspberry Pi 5, Raspberry Pi 4/400/CM4, Raspberry Pi 3/3+/3 A+/CM3 as well as Raspberry Pi Zero 2 W
      * [Hardkernel ODROID](en.Installation-ODROID) – ODROID-N2/N2+, ODROID-C4, ODROID-C2
      * [ASUS Tinker Board 2/2S](en.Installation-Tinkerboard2)
      * [Generic x86_64](en.Installation-Generic-x86_64) – standard x86_64 systems (e.g. Intel NUC) with UEFI boot
      * [Generic aarch64](en.Installation-Generic-x86_64) – standard ARM64 systems with UEFI boot

    * _Virtualization environment_:
      * [Proxmox Virtual Environment](en.Installation-Proxmox-VE)
      * [Home Assistant App](en.Installation-HomeAssistant)
      * [Docker Container (OCI)](en.Installation-Docker-OCI)
      * [Linux Container (LXC)](en.Installation-LXC)
      * [QEMU/KVM](en.Installation-QEmu)
      * [Kubernetes/K8s](en.Installation-Kubernetes)
      * [Synology Virtual Machine Manager](en.Installation-Synology-VMM)
      * [QNAP Virtualization Station](en.Installation-QNAP-VirtualizationStation)
      * [Unraid](en.Installation-UNRAID)
      * [XCP-ng/XenServer](en.Installation-XCPng)
      * [Oracle VirtualBox](en.Installation-VirtualBox)
      * [VMware ESXi](en.Installation-vmWare-ESXi)
      * [VMware Workstation Player](en.Installation-vmWare-Workstation-Player)
      * [Hyper-V](en.Installation-HyperV)

    > **Note:** Since version 3.87.6.20260313, OpenCCU is provided exclusively as a 64-bit system. Container variants (Docker/OCI, LXC, Kubernetes, Home Assistant) are therefore only available for **amd64** and **arm64** hosts. The following are no longer supported:
    > * Raspberry Pi 1, Raspberry Pi Zero/Zero W and Raspberry Pi 2 (last supported version: 3.85.7.20260131)
    > * [ASUS Tinker Board/Tinker Board S](en.Installation-Tinkerboard) (successor: ASUS Tinker Board 2/2S)

2. A microSD card, USB stick, SSD or eMMC storage with at least 8 GB or, for virtual machines, a virtual disk with at least 6 GB (recommended: 8 GB). Storage media with only 4 GB are no longer sufficient since version 3.87.6.20260509 (2 GB root file system).
3. At least 1 GB of RAM (absolute minimum), 2 GB or more are recommended.
4. To enable communication with HomeMatic/BidCos-RF/Homematic IP or HomeMatic Wired/Homematic IP Wired devices of eQ-3/ELV, one or a combination of the following radio/wired access hardware must be used:

   **RF/radio modules:**

   |  | | HomeMatic<br/>RF | Homematic IP<br/>RF | HomeMatic<br/>Wired | Homematic IP<br/>Wired
   | ----------- | ------ | :-------: | :---------: | :-------------: | :---------------: |
   | __Recommended:__ | | | | |
   | [RPI-RF-MOD](https://de.elv.com/p/elv-bausatz-smart-home-funk-modulplatine-fuer-raspberry-pi-3-b-rpi-rf-mod-P152941/) | GPIO Radio Module HAT | :white_check_mark: | :white_check_mark: | :white_check_mark:<br/><sub>`+ HMW-LGW`</sub> | :white_check_mark:<br/><sub>`+ HmIPW-DRAP`</sub> |
   | [HmIP-RFUSB](https://de.elv.com/p/elv-arr-bausatz-homematic-ip-rf-usb-stick-fuer-alternative-steuerungsplattformen-hmip-rfusb-P152306/) | USB Radio Module Stick | :white_check_mark: | :white_check_mark: | :white_check_mark:<br/><sub>`+ HMW-LGW`</sub> | :white_check_mark:<br/><sub>`+ HmIPW-DRAP`</sub> |
   | __Limited functionality:__ | | | | |
   | [HM-MOD-RPI-PCB](https://de.elv.com/p/elv-bausatz-homematic-ip-funkmodul-fuer-raspberry-pi-hm-mod-rpi-pcb-P142141/)<br/><sub>(no longer recommended)</sub> | GPIO Radio Module HAT | :white_check_mark: | :white_check_mark: | :white_check_mark:<br/><sub>`+ HMW-LGW`</sub> | :x: |
   | HmIP-RFUSB-TK<br/><sub>_Telekom OEM version_</sub><sup>1)</sup> | USB Radio Module Stick | :x: | :white_check_mark: | :x: | :x: |
   | [HM-CFG-USB-2](https://wiki.fhem.de/wiki/HM-CFG-USB_USB_Konfigurations-Adapter)<br/><sub>(no longer available)</sub> | USB Radio Module Stick | :white_check_mark: | :x: | :white_check_mark:<br/><sub>`+ HMW-LGW`</sub> | :x: |
   | __Not usable:__ | | | | |
   | PB-HULIP/TRXC2-USB<br/><sub>(unsupported! [see here](https://homematic-forum.de/forum/viewtopic.php?f=65&t=68238))</sub> | USB Radio Module Stick | :x: | :x: | :x: | :x: |
   | PB-HUL/HB-OCCU-USB<br/><sub>(unsupported! [see here](https://homematic-forum.de/forum/viewtopic.php?f=65&t=68238))</sub> | USB Radio Module Stick | :x: | :x: | :x: | :x: |

   <sup>1)</sup> When running in a container (Docker/OCI, LXC), at least `pivccu-modules-dkms` 1.0.88 (`generic_raw_uart` 1.32) is required on the host system; for the Home Assistant app, at least Home Assistant OS 17.1 is required.

   **USB/LAN adapter boards (for RPI-RF-MOD / HM-MOD-RPI-PCB):**

   |  | | HomeMatic<br/>RF | Homematic IP<br/>RF | HomeMatic<br/>Wired | Homematic IP<br/>Wired
   | ----------- | ------ | :-------: | :---------: | :-------------: | :---------------: |
   | __Recommended:__ | | | | |
   | [HB-RF-USB-2](https://www.viopcb.de/produkt/bausatz-hb-rf-usb-2/)<br/><sub>([Discussion](https://homematic-forum.de/forum/viewtopic.php?f=76&t=58988#p583815))</sub> | USB Radio Module Adapter | :white_check_mark: | :white_check_mark: | :white_check_mark:<br/><sub>`+ HMW-LGW`</sub> | :white_check_mark:<br/><sub>`+ RPI-RF-MOD`<br/>`+ HmIPW-DRAP`</sub> |
   | [HB-RF-ETH](https://www.viopcb.de/produkt/bausatz-hb-rf-eth-mit-poe/)<br/><sub>([Discussion](https://homematic-forum.de/forum/viewtopic.php?f=76&t=60150))</sub> | LAN Radio Module Adapter | :white_check_mark: | :white_check_mark: | :white_check_mark:<br/><sub>`+ HMW-LGW`</sub> | :white_check_mark:<br/><sub>`+ RPI-RF-MOD`<br/>`+ HmIPW-DRAP`</sub> |
   | __Supported:__ | | | | |
   | [HB-RF-USB](https://smartkram.de/produkt/platine-hb-rf-usb-tk/)<br/><sub>([Discussion](https://homematic-forum.de/forum/viewtopic.php?f=69&t=47691#p477528))</sub> | USB Radio Module Adapter | :white_check_mark: | :white_check_mark: | :white_check_mark:<br/><sub>`+ HMW-LGW`</sub> | :white_check_mark:<br/><sub>`+ RPI-RF-MOD`<br/>`+ HmIPW-DRAP`</sub> |

   **Wired/RS485 LAN/access gateway:**

   |  | | HomeMatic<br/>RF | Homematic IP<br/>RF | HomeMatic<br/>Wired | Homematic IP<br/>Wired
   | ----------- | ------ | :-------: | :---------: | :-------------: | :---------------: |
   | [HmIPW-DRAP](https://de.elv.com/p/homematic-ip-wired-smart-home-access-point-hmipw-drap-vde-zertifiziert-P152465/)<sup>2)</sup> | LAN Wired Access Point | :x: | :x: | :x: | :white_check_mark:<br/><sub>`+ RPI-RF-MOD`<br/>`/ HmIP-RFUSB`</sub> |
   | [HMW-LGW](https://de.elv.com/p/homematic-wired-rs485-lan-gateway-hutschienenmontage-hmw-lgw-o-dr-gs-eu-P103755) | LAN Wired Gateway | :x: | :x: | :white_check_mark: | :x: |

   **RF/radio LAN/access gateway/repeater:**

   |  | | HomeMatic<br/>RF | Homematic IP<br/>RF | HomeMatic<br/>Wired | Homematic IP<br/>Wired
   | ----------- | ------ | :-------: | :---------: | :-------------: | :---------------: |
   | [HmIP-HAP](https://de.elv.com/p/homematic-ip-smart-home-access-point-hmip-hap-P140887/)<sup>2)</sup> | LAN HmIP Access Point | :x: | :white_check_mark:<br/><sub>`+ RPI-RF-MOD`<br/>`/ HmIP-RFUSB`</sub> | :x: | :x: |
   | [HM-LGW](https://de.elv.com/p/homematic-funk-lan-gateway-hm-lgw-o-tw-w-eu-fuer-smart-home-hausautomation-P104029/) | LAN RF Gateway | :white_check_mark: | :x: | :white_check_mark:<br/><sub>`+ HMW-LGW` | :x: |
   | __No longer commercially available:__ | | | | |
   | [HM-CFG-LAN](https://wiki.fhem.de/wiki/HM-CFG-LAN_LAN_Konfigurations-Adapter)<br/><sub>(only with FW 0.965)</sub> | LAN RF Gateway | :white_check_mark: | :x: | :white_check_mark:<br/><sub>`+ HMW-LGW`</sub> | :x: |
   | [HM-Sys-sRP-Pl](https://wiki.fhem.de/wiki/HM-Sys-sRP-Pl_Funk-Zwischenstecker_Repeater) | HomeMatic RF Repeater | :white_check_mark: | :x: | :white_check_mark:<br/><sub>`+ HMW-LGW`</sub> | :x: |
   | __Not usable:__ | | | | |
   | [HmIP-WLAN-HAP](https://de.elv.com/p/homematic-ip-smart-home-wlan-access-point-hmip-wlan-hap-P153663/) | WLAN HmIP Access Point | :x: | :x: | :x: | :x: |

   <sup>2)</sup> When using the [Home Assistant app](en.Installation-HomeAssistant), the additional "OpenCCU HAP/DRAP-Helper" app is required for `HmIP-HAP` or `HmIPW-DRAP`.

5. Recommended: a reliable system time right at system startup. For this purpose, the `RPI-RF-MOD` has a built-in real-time clock (RTC); in all other setups, an NTP time source should be reachable at startup or an RTC module (see [Features](#improved-hardware-integration)) should be used, since some Homematic IP functions require a correct system time.

Which HomeMatic and Homematic IP devices are supported by OpenCCU is shown in the list of [supported devices](en.Supported-Devices).

## Features

By design, OpenCCU is 100% compatible with the operating system software of an eQ-3/ELV CCU central unit (CCU3) of the same version. This means that not only can the same Homematic / Homematic IP devices be paired/used, but OpenCCU also behaves fully compatibly in terms of functionality and WebUI. Furthermore, the complete configuration (backup) can be exchanged between the standard operating system software of eQ-3/ELV and OpenCCU, so that switching between the two operating systems is possible at any time.

In addition, however, OpenCCU comes with a whole range of improvements/extensions, new features and partly already integrated bug fixes that have either _not yet_ been adopted into the original CCU firmware of eQ-3/ELV or are not intended to be adopted for commercial reasons.

An excerpt of these partly exclusive features that OpenCCU offers compared to a CCU3 central unit:

### Improved Hardware Integration
  * Runs on current single-board computers (Raspberry Pi 3/4/5, ODROID, ASUS Tinker Board 2/2S) as well as generic x86_64/aarch64 systems (see [Requirements](#requirements)).
  * Can be run as a virtual machine in virtualization environments such as Proxmox VE, VMware ESXi, VirtualBox, Synology VMM, etc., as a container (Docker/OCI, LXC, Kubernetes) or as a Home Assistant app. For Proxmox VE/QEMU and XCP-ng, the respective guest agents are already integrated.
  * Use of the onboard LEDs to display the health status of the running system, so that the green LED flashes in the rhythm of the system load during normal operation and the red LED flashes regularly during startup or indicates storage access during operation.
  * Unlike the standard CCU, OpenCCU allows several connected radio modules to be combined into one system. For example, an `HmIP-RFUSB` can be operated together with an `HM-CFG-USB-2` to control Homematic IP and HomeMatic/BidCos-RF devices respectively, thus also ensuring optimized duty cycle behavior.
  * In combination with an `HM-MOD-RPI-PCB`, `RPI-RF-MOD` or `HmIP-RFUSB` radio module, an OpenCCU central unit can also be turned into a pure LAN gateway (`HM-LGW-O-TW-W-EU`), so that it can be used as an additional LAN gateway for HomeMatic/BidCos-RF communication with a main CCU system.
  * Support for running OpenCCU completely without a GPIO/USB radio module and using it as a purely LAN-based main CCU, thus operating it together with BidCos-RF LAN gateways (`HM-LGW-O-TW-W-EU`) in a network.
  * Support for running the system from externally USB-connected devices (USB stick, USB SSD, etc.), from an NVMe SSD (Raspberry Pi 5) or from internal eMMC storage (e.g. ODROID).
  * Optional WLAN/WiFi connectivity using the onboard WiFi functionality of a Raspberry Pi or via externally connected USB WLAN sticks.
  * Optional Bluetooth usage of the onboard Bluetooth functionality of a Raspberry Pi or via externally connected USB Bluetooth sticks.
  * Possibility of the so-called "USB gadget" mode to connect a Raspberry Pi 4/400/CM4 via USB cable to another system (Linux/macOS/Windows) and use it as an Ethernet router.
  * Hardware monitoring (e.g. undervoltage, CPU temperature, lifetime of the eMMC storage) including WebUI alarms in case of problems.
  * Use of compressed in-memory swap (ZRAM) for systems with little RAM.
  * Support for operating an uninterruptible power supply (UPS) using the following solutions:
    * [Network UPS Tools (NUT)](https://networkupstools.org/) – to connect an external UPS via USB or network (e.g. Synology NAS)
    * GPIO-based UPS systems that are plugged directly onto the GPIO bus of a Raspberry Pi:
      * [S.USV](https://s-usv.de/)
      * PiUSV+
      * [PiModules UPS PIco](https://pimodules.com/)
      * [StromPi2](https://joy-it.net/de/products/rb-StromPi2)
  * Support for the following so-called _Hardware Attached on Top (HAT)_ boards, which are plugged onto the GPIO of a Raspberry Pi and provide the following additional functionality:
    * [PiDesktop](https://community.element14.com/products/devtools/product-pages/w/documents/22485/desktop-computer-kit-for-raspberry-pi) – case with HAT, separate power button and additional RTC clock (PCF8563)
    * Argon ONE – case with power button and temperature-controlled fan
    * Pimoroni Fan SHIM – temperature-controlled fan
    * PiFace Shim RTC – real-time clock (RTC) HAT for Raspberry Pi
    * [DS3231](https://thepihut.com/products/mini-rtc-module-for-raspberry-pi) – real-time clock (RTC) HAT for Raspberry Pi
    * [DS1307](https://thepihut.com/products/ds1307-rtc-module-with-battery-for-raspberry-pi) – real-time clock (RTC) HAT for Raspberry Pi

### Improved Software Components
  * Additionally installed tools and services, e.g.:
    * `wiringPi` – GPIO library and tools for direct access to the GPIO bus (Raspberry Pi, ODROID).
    * `chrony` – use of Chrony instead of ntpd as the main NTP daemon.
    * `jq` – JSON parsing tool
    * `ethtool` – command line tool to obtain additional information about the network connection
    * `f2fs` – F2FS file system for optimized use of connected flash-based USB drives.
    * `monit` – monitoring of all important system services including a [WatchDog web interface](en.Expert-Features#monit-watchdog-web-interface)
    * `tailscale` – integrated Tailscale VPN client for secure remote access
    * `net-snmp` – SNMP service for integration into network monitoring systems
    * `triggerAlarm.tcl` – allows user-defined triggering of WebUI alarm messages
    * `updateAddonConfig.tcl` – simplified tool for adding/removing additional buttons in the WebUI control panel
  * Use of the latest Buildroot/Linux base operating system version for optimized system security.
  * Use of the latest Linux LTS kernel for improved system integration.

### Improved WebUI Functionality
Integration of now more than 80 additional modifications to the WebUI, providing the following additional features/improvements:
  * Firmware updates can be downloaded and installed directly from within the WebUI, without having to download the update file manually beforehand.
  * Additional control panel page "Advanced Settings" to configure various OpenCCU-specific functions (e.g. internet connection monitoring, LED control, automatic backups, HB-RF-ETH connection) directly in the WebUI.
  * Setup of the integrated Tailscale VPN access directly via the WebUI control panel.
  * Display of available updates of installed CCU add-ons directly on the WebUI start page.
  * Possibility to completely disable/hide service messages for selected devices. This allows unused devices to be put into a kind of "sleep mode" so that they do not constantly generate service messages until they are used again.
  * Direct listing of important status messages (e.g. "config pending", "unreach", etc.) within the WebUI device list as well as direct display of the RSSI transmit/receive values of paired radio-based Homematic / Homematic IP devices.
  * Additional display of the battery level and valve opening level in the WebUI view of radiator valve actuators (`HM-CC-RT-DN`, `HmIP-eTRV`).
  * Completely redesigned, improved script editor based on "CodeMirror", which provides the following improvements over the rudimentary script editor of the standard software:
    * display of line numbers
    * syntax highlighting
    * integrated, RegEx-based search & replace function as well as display of matches via the scroll bar
    * integrated "command completion" to get suggestions for function names while editing scripts
    * bracket-based code folding for better structuring of scripts
    * bracket highlighting to highlight the respective opening/closing bracket in a code block while editing
    * automatic insertion of closing brackets to avoid syntax errors
    * switchable fullscreen mode to edit larger scripts within the WebUI in an improved view
    * integration of additional keyboard shortcuts (e.g. `Ctrl-Q`: automatic folding/unfolding)
  * Possibility to additionally perform "equal" and "not equal" comparisons in conditions of WebUI programs.
  * Possibility to perform a forced boot into the recovery system directly from the WebUI, without having to press the button of the radio module.
  * Integration of improved routines for uploading/downloading larger files to/from the WebUI.
  * CCU add-on packages can be installed and used directly from the WebUI without a forced reboot.
  * Additional display of the number of security key changes performed so far (if this function has been enabled).
  * Possibility to sort all system variables added as user favorites alphabetically in the WebUI.
  * Fixed browser cache handling, so that manually clearing the browser cache is no longer necessary after a firmware update.
  * Added "Apple Touch" icons to get an appropriate icon when adding the WebUI as an iOS favorite on an iPad/iPhone.
  * Integration of various central bug fixes that would otherwise cause WebUI problems with spaces or special characters in various places.
  * System variables can additionally be configured and displayed as user favorites despite a previous assignment to a device.
  * Various layout/view improvements of all table views within the WebUI.
  * Improved and faster sorting and filtering in WebUI table views.
  * Improvements to the "DevConfig" extension, so that the RSSI values of Homematic IP devices are now displayed correctly as well.

### Improved CCU Functionality
  * Automatic generation of a `DutyCycle` system variable for the onboard radio module as well as every additional LAN RF gateway for direct monitoring of the prescribed radio utilization, including automatic WebUI alarms if the duty cycle value rises above 98% and a temporary suspension of radio communication is therefore imminent.
  * Weekly consistency check of the registration of all Homematic IP devices including WebUI alarms in case of detected inconsistencies (not in the LXC container).
  * Restoration of the last known system time at system startup if neither an RTC nor an NTP time source is available.

### Improved Security Features
  * The WebUI and all CCU services are only accessible from local/private networks by default. In addition, OpenCCU regularly checks whether the central unit is reachable unprotected from the internet (e.g. due to a port forwarding in the router) and warns about it via a WebUI alarm message.
  * The security certificates required for an encrypted HTTPS-based connection are generated directly within OpenCCU instead of having them generated in an insecure way via external servers. Expired certificates are replaced automatically.
  * HTTPS connections are only possible with current TLS versions (TLS 1.2 or newer).
  * Delivery of an appropriate `robots.txt` file to discourage web crawlers from including a system in their search in case it has mistakenly been made available on the internet.
  * If no free memory is available anymore, the required HomeMatic services are terminated as one of the last services, so that memory-hungry add-ons are terminated first and the general stability is not jeopardized.
  * Automatic nightly configuration backups as soon as a USB stick with sufficient storage space is connected.
  * Possibility to have the automatic nightly configuration backups performed to other external devices (e.g. a connected NAS/NFS drive).
  * Possibility to perform manual configuration backups via the SSH command line (`createBackup.sh`, `restoreBackup.sh`), see [Backup/Restore](en.Administration#backup--restore).

## Limitations

* No web-based configuration/setup option for the WLAN/Bluetooth connection (see [Expert Features](en.Expert-Features#wlanwifi-usage)).
* No web-based configuration/setup option for operation as a pure LAN gateway (see [Expert Features](en.Expert-Features#lan-gateway-mode)).
* No web-based configuration/setup option for the NUT-based UPS connection (see [Expert Features](en.Expert-Features#ups-clientserver-nut)).
* In the container variants (Docker/OCI, LXC, Kubernetes, Home Assistant), updates are performed via the respective platform and not via the WebUI. The network configuration and the kernel modules for the radio modules are provided by the host system.
* When using the Home Assistant app, `HmIP-HAP` or `HmIPW-DRAP` can only be used together with the additional "OpenCCU HAP/DRAP-Helper" app.
* The logic layer (ReGaHss) and the Homematic IP service (HMIPServer) are only provided by eQ-3 as binaries. Bugs in these components can therefore only be fixed by the manufacturer.

## License / Liability

_OpenCCU_ is developed as a full-fledged open-source project and is available under the Apache 2.0 license. OpenCCU can therefore be obtained free of charge by anyone as free software and used without any time limit. However, parts of the software used in OpenCCU are themselves available under other open-source licenses (such as LGPL, GPL, BSD, etc.) and are therefore also distributed under the respective license terms of this additionally shipped software. Furthermore, the HomeMatic-specific software components from [OpenCCU-Base](https://github.com/OpenCCU/OpenCCU-Base) included in OpenCCU are distributed under the terms of the "Homematic Software License" version 2.0 (HMSL 2.0). Exceptions (e.g. WebUI under Apache 2.0, kernel modules under GPL-2.0, libraries under LGPL-2.1) are listed in the [license overview of OpenCCU-Base](https://github.com/OpenCCU/OpenCCU-Base/blob/master/licenses/licenses.md).

```
Copyright 2015-2026 Jens Maus <mail@jens-maus.de> and Contributors

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

    http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.
```

**Branding & Artwork:** The OpenCCU logo and other graphics of the project are subject to the copyright of their respective authors. Any commercial or non-commercial reuse – especially in redistributed binaries or forks – is prohibited without prior written permission.

### Disclaimer
OPENCCU IS PROVIDED "AS IS" WITHOUT ANY EXPRESS OR IMPLIED WARRANTY, INCLUDING, BUT NOT LIMITED TO, THE WARRANTY OF FITNESS FOR THE INTENDED OR A PARTICULAR PURPOSE AND ANY INFRINGEMENT OF RIGHTS. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY DAMAGE OR OTHER CLAIMS, WHETHER ARISING FROM THE PERFORMANCE OF A CONTRACT, A TORT OR OTHERWISE IN CONNECTION WITH THE SOFTWARE OR OTHER USE OF THE SOFTWARE.

## Commercial Distribution

OpenCCU is a free open-source software project which, in accordance with the Apache 2.0 license, legally permits commercial reuse or marketing. However, it should also be mentioned here that the many commercial offers now available on the internet for purchasing a complete "OpenCCU central unit" are in no way coordinated with the developers of OpenCCU, nor is there any financial participation in the sales of such distributed complete OpenCCU packages.

Furthermore, the OpenCCU developers (also in accordance with the Apache 2.0 license) exclude any liability towards buyers of such commercially distributed OpenCCU central units and reserve the right to refuse any support/help requests with the note that no guarantee for correct functionality can be given for such commercially acquired central unit solutions if the official OpenCCU versions have not been installed by the users themselves.
