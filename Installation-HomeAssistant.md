<img src="images/ha/ha-addon-step0.png" width="400px" align="right">

Since version 3.55.10+, RaspberryMatic can be installed as a [Home Assistant](https://www.home-assistant.io/) Add-on. By doing so, it will run as a virtual appliance (based on Docker) within the Home Assistant's own operating system called [Home Assistant OS](https://www.home-assistant.io/hassio/installation/). Similar to the installation of RaspberryMatic on real hardware, this Home Assistant OS can be installed on a wide variety of systems, starting from e.g. a RaspberryPi to intelNUC systems or also as a pure virtual OVA-based appliance under, e.g. vmWare ESXi or Proxmox, etc.

By directly installing RaspberryMatic as a Home Assistant Add-on, rather than installing it exclusively on an own hardware or separate virtual appliance, the full functionality of RaspberryMatic is directly embedded into the standard Home Assistant user interface and thus can run in parallel with other Home Assistant provided IoT integrations like Philips HUE, SONOS, etc. This provides some superior features including the standard snapshotting functionality of Home Assistant OS.  

🚧 **WORK IN PROGRESS** 🚧 

Please note, that the add-on is still currently in experimental beta phase. While all the major WebUI-based functionality is completely integrated and already working, the use of GPIO-based RF modules (RPI-RF-MOD, HM-MOD-RPI-PCB) is still currently not smoothly integrated yet because the necessary linux kernel modules need to integrated into Home Assistant OS. Thus, this is still WIP and currently limited to cases where only HomeMatic/BidCos-RF devices are going to be used via a standard HomeMatic LAN-Gateway.

## Basic Installation
The basic installation of the Home Assistant Add-on of RaspberryMatic requires that a standard [Home Assistant OS](https://www.home-assistant.io/hassio/installation/) has already been preinstalled on the platform that the Add-on should be installed. If this requirement is already fulfilled the following steps can be performed for the basic Add-on installation:

1. **Open Add-on Repository setup:** For the Add-on to appear in the Home Assistant web interface, log into your preinstalled Home Assistant (e.g. `http://homeassistant.local:8123/`) with your favorite web browser. Then navigate to `Supervisor -> Add-on Store` and press the three vertical `⋮` (dots) at the top right corner. Then select "Repositories": ![](images/ha/ha-addon-step1.png)
2. **Add 'RaspberryMatic' Add-on repository:** Add the `https://github.com/jens-maus/RaspberryMatic` url as an additional Home Assistant Add-on repository: ![](images/ha/ha-addon-step2.png)
3. **Navigate to the RaspberryMatic Add-on configuration:** Close the "Manage add-on repositories" window and close down to the newly added "Home Assistant RaspberryMatic Add-on" section. Then select the RaspberryMatic add-on there: ![](images/ha/ha-addon-step3.png)
4. **Install the Add-on:** Press `INSTALL` to permanently install the RaspberryMatic Add-on in your Home Assistent system: ![](images/ha/ha-addon-step4.png)
5. **Install to Sidebar and Start Add-on:** As soon as the add-on is installed, buttons will appear in the Add-on info page. Click on `Show in sidebar` to be able to directly access the RaspberryMatic WebUI from within the Home Assistant user interface. Afterwards, press `START` to actually start RaspberryMatic. After starting it, you can view the progress of the startup in the `Log` tab of the Add-on info page. ![](images/ha/ha-addon-step5.png)
6. **Configure additional API ports:** If you would like to configure network access to the standard API network ports RaspberryMatic provides to access and query configures HomeMatic/homematicIP devices you can do so by switching to the `Configuration` tab on the add-on info page: ![](images/ha/ha-addon-step6.png)
7. **Access to CCU WebUI:** After startup of the RaspberryMatic add-on you can press on the `RaspberryMatic` entry in the sidebar of the Home Assistant user interface to access the standard CCU WebUI: ![](images/ha/ha-addon-step7.png)

## Installation of Home Assistant "HomeMatic integration"

https://www.home-assistant.io/integrations/homematic/
