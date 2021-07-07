Using translation extension from firefox. https://github.com/FilipePS/Traduzir-paginas-web


_RaspberryMatic_ is an alternative, open source-based operating system for the commercially developed _CCU3_ or _ELV-Charly_ control panels for using HomeMatic / BidCos-RF or homematicIP hardware from the eQ3 / ELV group of companies.  RaspberryMatic has set itself the goal of not only providing the complete range of functions of a so-called  _HomeMatic CCU SmartHome-Zentrale_ for cloud-free use of HomeMatic devices for freely available single-board computers (SBC) such as the RaspberryPi, ASUS Tinkerboard or as a virtualized variant for modern virtualization environments (e.g. vmWare ESXi, Proxmox, VirtualBox) do.  It has also set itself the goal of bringing improvements or bug fixes on various levels (WebUI, Linux operating system, etc.) that are not (yet) available in the original CCU firmware of eQ3 / ELV.

 For communication with HomeMatic devices, RaspberryMatic makes use of the fact that, for a number of years now, eQ3 / ELV has not only used USB-based radio / communication hardware (HmIP-RFUSB, HM-CFG-USB) but also GPIO-based radio modules (RPI-RF-MOD , HM-MOD-RPI-PCB), which can be plugged directly into the GPIO interface of an SBC and can be used for communication with BidCos-RF (HmRF) and / or homematicIP (HmIP) components.  Furthermore, these can also be connected using suitable GPIO adapter boards such as HB-RF-USB / HB-RF-USB-2 via USB and thus also allow use as a virtual machine under a virtualization environment such as vmWare ESXi.

 RaspberryMatic is distributed in the form of complete images (* .img or * .ova), which can be used with suitable tools (e.g. etcher) on a microSD card, USB stick / hard drive, eMMC or as a complete virtual machine and thus is used as an independent operating system for communication / control / configuration of HomeMatic components.  It follows the approach of a completely independent distribution and does not require any host operating system such as Raspbian / Debian.  This has a number of advantages that increase stability and performance - but also has the disadvantage that third-party software (such as ioBroker, apache, mysql, etc.) can only be operated on the same system via the integrated "CCU-Addon" system can.  In this respect, RaspberryMatic claims to be a full operating system replacement for a CCU central unit and not to expand an existing Linux system with the functionality of a CCU central unit.

 ## Requirements

 RaspberryMatic can currently be installed on the following commercially available complete hardware (computer + HomeMatic communication module):

 * [CCU3] (Installation-CCU3)
 * [ELV-Charly] (Installation-ELV-Charly)

 or install it on the following self-assembled SBC / communication hardware or under the following virtualization environments:

 1. Hardware / virtualization environment:
     * _Hardware_:
       * [RaspberryPi] (Installation-RaspberryPi)
       * [ASUS Tinkerboard] (installation tinkerboard)
       * [Intel NUC] (Installation-IntelNUC)

     * _Virtualization Environment_:
       * [vmWare ESXi] (installation-vmWare-ESXi)
       * [Proxmox Virtual Environment] (Installation-Proxmox-VE)
       * [Oracle VirtualBox] (Installation-VirtualBox)
       * [Synology Virtual Machine Manager] (Installation-Synology-VMM)
       * [QNAP VirtualizationStation] (Installation-QNAP-VirtualizationStation)
       * [vmWare Workstation Player] (Installation-vmWare-Workstation-Player)
       * [QEmu / KVM] (Installation-QEmu)
       * [HyperV] (Installation-HyperV)
       * [Docker / OCI] (Installation-Docker-OCI)
       * [Kubernetes / K8s] (Installation-Kubernetes)
       * [Home Assistant Add-on] (Installation-HomeAssistant)

 2. A microSD / USB stick / SSD / eMMC or virtual hard disk size of at least 8 GB.
 3. To enable communication with HomeMatic / BidCos-RF / homematicIP or HomeMatic-Wired / homematicIP-Wired devices from the company eQ3 / ELV, one or a combination of the following radio / wired access hardware must be used:

    ** RF / radio modules: **

    |  |  |  HomeMatic <br/> Funk |  homematicIP <br/> Funk |  HomeMatic <br/> Wired |  homematicIP <br/> Wired
    |  ----------- |  ------ |  : -------: |  : ---------: |  : -------------: |  : ---------------: |
    |  [RPI-RF-MOD] (https://www.elv.de/homematic-funk-modulplatine-fuer-raspberry-pi-3-rpi-rf-mod-komplettbausatz.html) |  GPIO radio module HAT |  : heavy_check_mark: |  : heavy_check_mark: |  : heavy_check_mark: <br/> <sub> + HMW-LGW </sub> |  : heavy_check_mark: <br/> <sub> + HmIPW-DRAP </sub> |
    |  [HM-MOD-RPI-PCB] (http://www.elv.de/homematic-funkmodul-fuer-raspberry-pi-bausatz.html) |  GPIO radio module HAT |  : heavy_check_mark: |  : heavy_check_mark: |  : heavy_check_mark: <br/> <sub> + HMW-LGW </sub> |  : heavy_multiplication_x: |
    |  [HmIP-RFUSB] (https://www.elv.de/elv-homematic-ip-rf-usb-stick-hmip-rfusb-fuer-alternative-steuerungsplattformen-arr-bausatz.html) |  USB radio module stick |  : heavy_multiplication_x: |  : heavy_check_mark: |  : heavy_multiplication_x: |  : heavy_multiplication_x: |
    |  [HM-CFG-LAN] (https://wiki.fhem.de/wiki/HM-CFG-LAN_LAN_Konfigurations-Adapter) <br/> <sub> (obsolete) </sub> |  LAN radio module |  : heavy_check_mark: |  : heavy_multiplication_x: |  : heavy_multiplication_x: |  : heavy_multiplication_x: |
    |  [HM-CFG-USB-2] (https://wiki.fhem.de/wiki/HM-CFG-USB_USB_Konfigurations-Adapter) <br/> <sub> (obsolete) </sub> |  USB radio module stick |  : heavy_check_mark: |  : heavy_multiplication_x: |  : heavy_multiplication_x: |  : heavy_multiplication_x: |
    |  [PB-HULIP] (https://www.piotek.de/PB-HULIP) / [TRXC2-USB] (https://shop.busware.de/product_info.php/products_id/128) <br/> < sub> (unsupported! [see here] (https://homematic-forum.de/forum/viewtopic.php?f=65&t=68238)) </sub> |  USB radio module stick |  : heavy_multiplication_x: |  : heavy_multiplication_x: |  : heavy_multiplication_x: |  : heavy_multiplication_x: |
    |  [PB-HUL] (https://www.piotek.de/PB-HUL) / [HB-OCCU-USB] (https://shop.busware.de/product_info.php/products_id/129) <br / > <sub> (unsupported! [see here] (https://homematic-forum.de/forum/viewtopic.php?f=65&t=68238)) </sub> |  USB radio module stick |  : heavy_multiplication_x: |  : heavy_multiplication_x: |  : heavy_multiplication_x: |  : heavy_multiplication_x: |

    ** USB / LAN adapter boards (for RPI-RF-MOD / HM-MOD-RPI-PCB): **

    |  |  |  HomeMatic <br/> Funk |  homematicIP <br/> Funk |  HomeMatic <br/> Wired |  homematicIP <br/> Wired
    |  ----------- |  ------ |  : -------: |  : ---------: |  : -------------: |  : ---------------: |
    |  [HB-RF-USB] (https://smartkram.de/produkt/platine-hb-rf-usb-tk/) <br/> <sub> ([Discussion] (https://homematic-forum.de /forum/viewtopic.php?f=69&t=47691#p477528)) </sub> |  USB radio module adapter |  : heavy_check_mark: |  : heavy_check_mark: |  : heavy_check_mark: <br/> <sub> + HMW-LGW </sub> |  : heavy_check_mark: <br/> <sub> + RPI-RF-MOD <br/> + HmIPW-DRAP </sub> |
    |  [HB-RF-USB-2] (https://smartkram.de/produkt/platine-hb-rf-usb-2/) <br/> <sub> ([Discussion] (https: // homematic-forum .de / forum / viewtopic.php? f = 76 & t = 58988 # p583815)) </sub> |  USB radio module adapter |  : heavy_check_mark: |  : heavy_check_mark: |  : heavy_check_mark: <br/> <sub> + HMW-LGW </sub> |  : heavy_check_mark: <br/> <sub> + RPI-RF-MOD <br/> + HmIPW-DRAP </sub> |
    |  [HB-RF-ETH] (https://smartkram.de/produkt/platine-hb-rf-eth/) <br/> <sub> at least.  3.55.10+ ([Discussion] (https://homematic-forum.de/forum/viewtopic.php?f=76&t=60150)) </sub> |  LAN radio module adapter |  : heavy_check_mark: |  : heavy_check_mark: |  : heavy_check_mark: <br/> <sub> + HMW-LGW </sub> |  : heavy_check_mark: <br/> <sub> + RPI-RF-MOD <br/> + HmIPW-DRAP </sub> |

    ** Wired / RS485 LAN / Access-Gateway: **

    |  |  |  HomeMatic <br/> Funk |  homematicIP <br/> Funk |  HomeMatic <br/> Wired |  homematicIP <br/> Wired
    |  ----------- |  ------ |  : -------: |  : ---------: |  : -------------: |  : ---------------: |
    |  [HmIPW-DRAP] (https://de.elv.com/homematic-ip-wired-access-point-drap-vde-zertifikated-152465) |  LAN Wired Access Point |  : heavy_multiplication_x: |  : heavy_multiplication_x: |  : heavy_multiplication_x: |  : heavy_check_mark: <br/> <sub> + RPI-RF-MOD </sub> |
    |  [HMW-LGW-O-DR-GS-EU] (https://de.elv.com/homematic-wired-rs485-lan-gateway-hutschienen Montage-hmw-lgw-o-dr-gs-eu-fuer- smart-home-home-automation-103755) |  LAN wired gateway |  : heavy_multiplication_x: |  : heavy_multiplication_x: |  : heavy_check_mark: |  : heavy_multiplication_x: |

    ** RF / radio LAN / Access gateway (repeater): **

    |  |  |  HomeMatic <br/> Funk |  homematicIP <br/> Funk |  HomeMatic <br/> Wired |  homematicIP <br/> Wired
    |  ----------- |  ------ |  : -------: |  : ---------: |  : -------------: |  : ---------------: |
    |  [HmIP-HAP] (https://de.elv.com/homematic-ip-access-point-hmip-hap-fuer-smart-home-hausautomation-140887) <br/> <sub> at least.  3.53.30+ </sub> |  LAN HmIP Access Point |  : heavy_multiplication_x: |  : heavy_check_mark: <br/> <sub> + RPI-RF-MOD </sub> |  : heavy_multiplication_x: |  : heavy_multiplication_x: |
    |  [HM-LGW-O-TW-W-EU] (https://de.elv.com/homematic-funk-lan-gateway-hm-lgw-o-tw-w-eu-fuer-smart-home- home-automation-104029) |  LAN RF gateway |  : heavy_check_mark: |  : heavy_multiplication_x: |  : heavy_multiplication_x: |  : heavy_multiplication_x: |

 ## Features

 Due to its system, RaspberryMatic is 100% compatible with the operating system software of a CCU control center from the company eQ3 / ELV (CCU2 / CCU3) (which has the same version status).  This means that not only can the same HomeMatic / homematicIP devices be trained / used, RaspberryMatic is also completely compatible in terms of functionality and WebUI.  Furthermore, the complete configuration can be exchanged between the standard operating system software of eQ3 / ELV and RaspberryMatic and a change between the two operating systems is therefore possible at any time.

 In addition, RaspberryMatic brings a whole range of improvements / extensions, new features and partially already integrated bug fixes, which either _not yet_ have been adopted in the original CCU firmware by the company eQ3 / ELV or should not be adopted from a commercial point of view.

 An excerpt of these partially exclusive features that RaspberryMatic brings with it compared to a CCU2 / CCU3 control center can be viewed here:

 #### Improved hardware integration
   * Runs on ** all ** RaspberryPi and ASUS Tinkerboard single-board computer models
   * Can be operated as a virtualized x86 variant under virtualization environments such as vmWare ESXi, Proxmox, VirtualBox, Synology VMM, etc.
   * Use of the onboard LEDs to display the health status of the running system, so that the green LED flashes in the normal state in the rhythm of the system load and the red LED either flashes regularly during start-up or signals an error.
   * Contrary to the standard CCU, several connected radio modules can be combined into one system with RaspberryMatic.  For example, an `HmIP-RFUSB` can be operated together with an` HM-CFG-USB-2` in order to control the homematicIP and HomeMatic / BidCos-RF devices and thus also ensure an optimized duty cycle behavior.
   * A RaspberryMatic central unit can also be converted into a pure LAN gateway (`HM-LGW-O-TW-W-EU`) in combination with an` HM-MOD-RPI-PCB` radio module, so that it can be used as an additional LAN gateway can be used for HomeMatic / BidCos-RF communication with a main CCU system.
   * Support to operate RaspberryMatic completely without GPIO / USB radio module and to use it as a pure LAN-based main CCU and thus with BidCos-RF LAN gateways (`HM-LGW-O-TW-W-EU`) in a network to operate.
   * Support to operate the system via external USB connected devices (USB stick, USB SSD, etc.) or to install it on any internal eMMC memory (e.g. ASUS Tinkerboard S).
   * Possible WLAN / WiFi connection using the onboard WiFi functionality of a RaspberryPi, ASUS Tinkerboard or via externally connected USB WiFi sticks.
   * Possible Bluetooth use of the onboard Bluetooth functionality of a RaspberryPi, ASUS Tinkerboard or via externally operated USB Bluetooth sticks.
   * Possibility of the so-called "USB Gadget" operation to connect a RaspberryPi Zero or RaspberryPi Zero W to another system (Linux / macOS / Windows) via USB cable and to use this as an Ethernet router.
   * Support for commissioning an uninterruptible power supply (UPS) via the following solutions:
     * [Network UPS Tools (NUT)] (http://networkupstools.org/) - To connect an external UPS via USB or network (e.g. Synology NAS)
     * GPIO-based UPS systems that are plugged directly onto the GPIO bus of a RaspberryPi / Tinkerboard:
       * [S.USV] (http://www.s-usv.de/)
       * [PiUSV +] (https://www.reichelt.de/?ARTICLE=169883)
       * [PiModules UPS PIco] (http://pimodules.com/)
       * [StromPi2] (https://strompi.joy-it.net/strompi-2/)
       * [StromPi3] (https://strompi.joy-it.net/strompi-3/) (must be in the so-called 'Serialless' mode with [current firmware] (https://github.com/joy-it/strompi3 ) operate)
    * Support for the following so-called _Hardware Attached on Top (HAT) _ boards that are plugged into the GPIO of a RaspberryPi / Tinkerboard and offer the following additional functionality:
       * [PiDesktop] (http://de.farnell.com/element14/pi-desktop/element-14-pi-desktop-hatencl/dp/2687142) - Housing with HAT us separate power button and additional RTC clock ( PCF8563)
       * [PiFace Shim RTC] (http://www.piface.org.uk/products/piface_clock/) - RealTimeClock (RTC) HAT for RaspberryPi
       * [DS3231] (https://thepihut.com/products/mini-rtc-module-for-raspberry-pi) - RealTimeClock (RTC) HAT for RaspberryPi
       * [DS1307] (https://thepihut.com/products/ds1307-rtc-module-with-battery-for-raspberry-pi) - RealTimeClock (RTC) HAT for RaspberryPi

 #### Improved software components
   * Integration of the latest community versions of the logic engine (ReGaHss) to provide the latest bug fixes and new features in the WebUI logic layer.
   * Additionally installed auxiliary programs for use e.g. via the command line:
     * `wiringPi` - GPIO library and tools to access the GPIO bus directly.
     * `chrony` - use of Chrony instead of ntpd as main NTP daemon.
     * `jq` - JSON parsing tool
     * `ethtool` - command line tool to get additional information about the network connection
     * `f2fs` - F2FS file system for the optimized use of connected flash-based USB drives.
     * `triggerAlarm.tcl` - Allows user-specific triggering of WebUI alarm messages
     * `updateAddonContig.tcl` - Simplified tool for adding / removing additional buttons in the WebUI control panel
   * Use of the latest Buildroot / Linux basic operating system version for optimized system security.
   * Use of the latest Linux LTS kernel for improved system integration.

 #### Improved WebUI functionalities
 Integration of more than 40 additional third-party modifications to the WebUI in order to receive the following additional features / improvements:
   * Possibility to completely deactivate / hide the service messages for selected devices.  This allows unused devices to be put into a kind of "sleep mode" so that they do not continually generate service messages until they are used again.
   * Direct listing of important status messages (eg "config pending", "unreach", etc.) within the WebUI device list as well as direct display of the RSSI send / receive values ​​of the taught-in radio-based HomeMatic / homematicIP devices.
   * Additional representation of the battery level and valve opening degree in the WebUI representation of radiator valve actuators (`HM-CC-RT-DN`,` HMIP-eTRV`).
   * Completely redesigned, improved script editor based on "CodeMirror" which brings the following improvements over the rudimentary scripting editor of the standard software:
     * Display of the line numbers
     * Syntax highlighting
     * Integrated, RegEx-based search & replace function as well as display of matches via scroll bar
     * Integrated "command completion" to receive suggestions for function names when editing scripts
     * Bracket-based code folding for better structuring of scripts
     * Bracket highlighting to highlight the respective opening / closing bracket in a code block while editing
     * Automatic addition of closing brackets to avoid syntax errors
     * Activatable fullscreen mode to receive larger scripts within the WebUI in an improved view
     * Integration of additional keyboard shortcuts (e.g. `Ctrl-Q`: automatic folding / unfolding)
   * Possibility to also carry out "equal" and "unequal" comparisons in conditions in WebUI programs.
   * Possibility to perform a forced boot process into the recovery system directly from the WebUI without having to press the button on the radio module.
   * Integration of improved routines for file upload / download of larger files from / to the WebUI.
   * CCU addon packages can be installed and used directly from the WebUI without a forced restart.
   * Additional display of the number of previously made security key changes (if this function has been activated).
   * Possibility of having all system variables added as user favorites sorted alphabetically in the WebUI.
   * Repaired browser cache handling so that after a firmware update it is no longer necessary to manually clear the browser cache.
   * Added "Apple Touch" icon functionality to get a corresponding icon when adding the WebUI as an iOS favorite on an iPad / iPhone.
   * Integration of various central bug fixes, which otherwise cause WebUI problems with spaces or special characters in different places.
   * System variables can now also be configured as user favorites and displayed accordingly, despite a previous assignment of a variable to a device.
   * Various layout / view improvements for all table displays within the WebUI.
   * Improved or accelerated display of sorting and filtering in WebUI table views.
   * Improvements in the "DevConfig" extension, so that the RSSI values ​​of homematicIP devices can now also be displayed correctly.

 #### Improved CCU functionality
   * Automatic generation of a `DutyCycle` system variable for the onboard radio module and each additional LAN-RF gateway for direct monitoring of the prescribed radio utilization as well as automatic WebUI alarms if the duty cycle value rises above 98% and a temporary suspension of radio communication is imminent.

 #### Improved security features
   * The necessary security certificates for the use of an encrypted HTTPS-based connection are generated directly within RaspberryMatic, instead of having these certificates generated in an insecure way via external servers.
   * Delivery of a corresponding `robots.txt` file in order to dissuade any web crawlers from integrating a system into the search if it was incorrectly made available via the Internet.
   * If the main memory is no longer available / free, the necessary HomeMatic services are now terminated prematurely as one of the last services, so that it should be ensured that the services of any memory-hungry add-ons should be terminated first so as not to endanger the general stability.
   * Carry out automatic nightly configuration backups as soon as a USB stick with sufficient storage space is connected.
   * Possibility to have the automatic nightly configuration backups carried out on other external devices (e.g. connected NAS / NFS drive).
   * Possibility to perform manual configuration backups using the SSH command line (`createBackup.sh`,` restoreBackup.sh`)

 ## Limitations / restrictions

 * No web-based configuration / setup option for the WLAN / Bluetooth connection (WIP)
 * No web-based configuration / setup option for commissioning as a pure LAN gateway (WIP)
 * No web-based configuration / setup option for the configuration of the NUT-based UPS connection (WIP)

 ## License / liability

 _RaspberryMatic_ is being developed as a full-fledged open source project and is available under the Apache 2.0 license.  Thus, RaspberryMatic can be obtained as free software by everyone free of charge and used indefinitely.  However, parts of the software used in RaspberryMatic are themselves available under other OpenSource licenses (such as LPGPL, GPL, BSD, etc.) and are therefore also sold under the respective license conditions of these additionally delivered software.  Furthermore, the HomeMatic-specific software components contained in RaspberryMatic, which originate from the eQ3 project as part of the [OCCU] (https://github.com/eq-3/occu) project, are subject to the terms of the [HomeMatic software license conditions] (https://github.com/eq-3/occu/blob/master/LicenseDE.txt) included.

 ``
 Copyright 2015-2020 Jens Maus <mail@jens-maus.de> and Contributors

 Licensed under the Apache License, Version 2.0 (the "License");
 You may not use this file except in compliance with the license.
 You may obtain a copy of the License at

     http://www.apache.org/licenses/LICENSE-2.0

 Unless required by applicable law or agreed to in writing, software
 distributed under the license is distributed on an "AS IS" BASIS,
 WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 See the License for the specific language governing permissions and
 limitations under the license.
 ``

 ### Disclaimer
 RASPBERRMATIC IS PROVIDED WITHOUT ANY WARRANTY, EXPRESS OR IMPLIED, INCLUDING THE WARRANTY FOR USE FOR THE INTENDED OR PARTICULAR PURPOSE, BUT NOT LIMITED TO ANY INFRINGEMENT.  IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDER BE LIABLE FOR ANY DAMAGE OR OTHER CLAIMS, WHETHER AS A RESULT OF THE PERFORMANCE OF A CONTRACT, DELICATE OR OTHERWISE IN CONNECTION WITH THE SOFTWARE OR OTHER USE OF THE SOFTWARE

 ## Commercial distribution

 RaspberryMatic is a free OpenSource software project that, in accordance with the Apache 2.0 license, legally allows commercial reuse or marketing.  It should also be mentioned here, however, that the commercial offers for the purchase of a complete "RaspberryMatic CCU center", which are now widely available on the Internet, are in no way coordinated with the developers of RaspberryMatic or even have any financial interests in the respective sales of such complete RaspberryMatic packages exist.

 Furthermore, the RaspberryMatic developers (also in accordance with the Apache 2.0 license) exclude any liability towards the buyer of such commercially distributed RaspberryMatic central units and reserve the right to refuse any support / help requests by stating that there are no commercially acquired central solutions A guarantee for the correct function can be given if the official RaspberryMatic versions were not installed independently.
