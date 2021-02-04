<img src="images/ha/ha-addon-step0.png" width="350px" align="right">

Since version 3.55.10+, RaspberryMatic can be installed as a [Home Assistant](https://www.home-assistant.io/) Add-on. By doing so, it will run as a virtual appliance (based on Docker) within the Home Assistant's own operating system called [Home Assistant OS](https://www.home-assistant.io/hassio/installation/). Similar to the installation of RaspberryMatic on real hardware, this Home Assistant OS can be installed on a wide variety of systems, starting from e.g. a RaspberryPi to intelNUC systems or also as a pure virtual OVA-based appliance under, e.g. vmWare ESXi or Proxmox, etc.

By directly installing RaspberryMatic as a Home Assistant Add-on, rather than installing it exclusively on an own hardware or separate virtual appliance, the full functionality of RaspberryMatic is directly embedded into the standard Home Assistant user interface and thus can run in parallel to other IoT integrations like Philips HUE, SONOS, etc. on the same device. This provides some superior features including the standard snapshotting functionality of Home Assistant OS.  

🚧 **WORK IN PROGRESS** 🚧 

Please note, that the add-on is still currently in experimental beta phase. While all the major WebUI-based functionality is completely integrated and already working, the use of GPIO-based RF modules (RPI-RF-MOD, HM-MOD-RPI-PCB) is still currently not smoothly integrated yet because the necessary linux kernel modules need to integrated into Home Assistant OS. Thus, this is still WIP and currently limited to cases where only HomeMatic/BidCos-RF devices are going to be used via a standard HomeMatic LAN-Gateway.

## Basic Installation


## Installation of Home Assistant "HomeMatic integration"

https://www.home-assistant.io/integrations/homematic/
