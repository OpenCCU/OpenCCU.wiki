_*English Translation Source Credits* - 1 button google translation extension for Firefox or Google Chrome._
_https://github.com/FilipePS/Traduzir-paginas-web_

_RaspberryMatic_ is an alternative, open source-based operating system for the commercially developed _CCU3_ or _ELV-Charly_ control panels for using HomeMatic / BidCos-RF or homematicIP hardware from the eQ3 / ELV group of companies. RaspberryMatic has set itself the goal of not only providing the complete range of functions of a so-called _HomeMatic CCU SmartHome-Zentrale_ for cloud-free use of HomeMatic devices for freely available single-board computers (SBC) such as the RaspberryPi, ASUS Tinkerboard or as a virtualized variant for modern virtualization environments (e.g. vmWare ESXi, Proxmox, VirtualBox) do. It has also set itself the goal of bringing improvements or bug fixes on various levels (WebUI, Linux operating system, etc.) that are not (yet) available in the original CCU firmware of eQ3 / ELV.

For communication with HomeMatic devices, RaspberryMatic makes use of the fact that, for several years now, eQ3 / ELV has not only used USB-based radio / communication hardware (HmIP-RFUSB, HM-CFG-USB) but also GPIO-based radio modules (RPI-RF-MOD , HM-MOD-RPI-PCB), which can be plugged directly into the GPIO interface of an SBC and can be used for communication with BidCos-RF (HmRF) and / or homematicIP (HmIP) components. Furthermore, these can also be connected using suitable GPIO adapter boards such as HB-RF-USB / HB-RF-USB-2 via USB and thus also allow use as a virtual machine under a virtualization environment such as vmWare ESXi.

RaspberryMatic is distributed in the form of complete images (* .img or * .ova), which can be used with suitable tools (e.g. etcher) on a microSD card, USB stick / hard drive, eMMC or as a complete virtual machine and thus is used as an independent operating system for communication / control / configuration of HomeMatic components. It follows the approach of a completely independent distribution and does not require any host operating system such as Raspbian / Debian. This has a number of advantages that increase stability and performance - but also has the disadvantage that third-party software (such as ioBroker, apache, mysql, etc.) can only be operated on the same system via the integrated "CCU-Addon" system can. In this respect, RaspberryMatic claims to be a full-fledged operating system replacement for a CCU central unit and not to expand an already existing Linux system with the functionality of a CCU central unit.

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

   | | | HomeMatic <br/> Funk | homematicIP <br/> Funk | HomeMatic <br/> Wired | homematicIP <br/> Wired
   | ----------- | ------ | : -------: | : ---------: | : -------------: | : ---------------: |
   | [RPI-RF-MOD] (https://www.elv.de/homematic-funk-modulplatine-fuer-raspberry-pi-3-rpi-rf-mod-komplettbausatz.html) | GPIO radio module HAT | : heavy_check_mark: | : heavy_check_mark: | : heavy_check_mark: <br/> <sub> + HMW-LGW </sub> | : heavy_check_mark: <br/> <sub> + HmIPW-DRAP </sub> |
   | [HM-MOD-RPI-PCB] (http://www.elv.de/homematic-funkmodul-fuer-raspberry-pi-bausatz.html) | GPIO radio module HAT | : heavy_check_mark: | : heavy_check_mark: | : heavy_check_mark: <br/> <sub> + HMW-LGW </sub> | : heavy_multiplication_x: |
   | [HmIP-RFUSB] (https://www.elv.de/elv-homematic-ip-rf-usb-stick-hmip-rfusb-fuer-alternative-steuerungsplattformen-arr-bausatz.html) | USB radio module stick | : heavy_multipl