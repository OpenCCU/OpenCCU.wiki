<img src="images/ha/ha-addon-step0.png" width="400px" align="right">

RaspberryMatic can be installed as a [Home Assistant](https://www.home-assistant.io/) Add-on. By doing so, it will run as a virtual appliance (based on Docker) within the Home Assistant's own operating system called [Home Assistant OS](https://www.home-assistant.io/hassio/installation/). Similar to the installation of RaspberryMatic on real hardware, this Home Assistant OS can be installed on a wide variety of systems, starting from e.g. a RaspberryPi to intelNUC systems or also as a pure virtual OVA-based appliance under, e.g. vmWare ESXi or Proxmox, etc.

By directly installing RaspberryMatic as a Home Assistant Add-on, rather than installing it exclusively on an own hardware or separate virtual appliance, the full functionality of RaspberryMatic is directly embedded into the standard Home Assistant user interface and thus can run in parallel with other Home Assistant provided IoT integrations like Philips HUE, SONOS, etc. This provides some superior features including the standard snapshotting functionality of Home Assistant OS.  

🚧 **WORK-IN-PROGRESS** 🚧<br/>
This add-on tries to provide all features of a standard, e.g. RaspberryPi or OVA-based RaspberryMatic CCU system.<br/>**Please note:** due to the restrictive docker-based nature of Home Assistant, some of the features require additional operating system modules which are **not yet** available. This currently limits the HomeMatic/homematicIP connectivity to the use of the HmIP-RFUSB, HM-LGW-O-TW-W-EU, HM-CFG-USB-2, HM-CFG-LAN and HMW-LGW-O-DR-GS-EU. Support for e.g. the GPIO-based RF modules (RPI-RF-MOD, HM-MOD-RPI-PCB) is currently *under development* (see [#1087](https://github.com/jens-maus/RaspberryMatic/issues/1087)).

## Pre-Installation Steps
Depending on the actual use-case of the Home Assistant RaspberryMatic Add-on you might have to perform certain pre-installation steps so that the Add-on can work correctly on your selected platform.

1. **Installation of HomeAssistant OS 6.0**: To make sure that the Add-on works correctly within Home Assistant OS, it is necessary that you make sure that you are using HomeAssistant OS version 6.0 or higher. To do so, please make sure to download+install HAos version 6.0+ from https://github.com/home-assistant/operating-system/releases
2. If you use a RaspberryPi, Tinkerboard or ODROID and want to use a `RPI-RF-MOD`/`HM-MOD-RPI-PCB` directly connected to the GPIO bus, make sure to...
    * either mount the flashed sd card / emmc locally to be able to access the `config.txt`/`haos-config.txt` file located on the boot partition.
    * or use a [SSH Login](https://github.com/adamoutler/HassOSConfigurator#hassos-ssh-port-22222-configurator) later on to log in via SSH remotely
    * or connect a HDMI Monitor+keyboard and `login` in the console
    * *On RaspberryPi*: edit the `/mnt/boot/config.txt` file and uncomment the following lines at the bottom:
    ```sh
    # Uncomment this to enable GPIO support for RPI-RF-MOD/HM-MOD-RPI-PCB
    enable_uart=1
    dtparam=i2c_arm=on
    dtoverlay=miniuart-bt
    dtoverlay=rpi-rf-mod
    ```
    * *On Tinkerboard or ODROID*: edit the `/mnt/boot/haos-config.txt` file and uncomment the following lines at the bottom:
    ```sh
    # Uncomment this to enable GPIO support for RPI-RF-MOD/HM-MOD-RPI-PCB
    overlays=rpi-rf-mod
    ```

## Add-on Installation Steps
The basic Home Assistant Add-on installation of RaspberryMatic requires that a standard [Home Assistant OS](https://www.home-assistant.io/hassio/installation/) has already been preinstalled on the platform that the Add-on should be installed. If this requirement is already fulfilled the following steps can be performed for the basic Add-on installation:

1. **Open Add-on Repository setup:** For the Add-on to appear in the Home Assistant web interface, log into your preinstalled Home Assistant (e.g. `http://homeassistant.local:8123/`) with your favorite web browser. Then navigate to `Supervisor -> Add-on Store` and press the three vertical `⋮` (dots) at the top right corner. Then select "Repositories": ![](images/ha/ha-addon-step1.png)
2. **Add 'RaspberryMatic' Add-on repository:** Add the `https://github.com/jens-maus/RaspberryMatic` url as an additional Home Assistant Add-on repository: ![](images/ha/ha-addon-step2.png)
3. **Navigate to the RaspberryMatic Add-on configuration:** Close the "Manage add-on repositories" window and close down to the newly added "Home Assistant RaspberryMatic Add-on" section. Then select the RaspberryMatic add-on there: ![](images/ha/ha-addon-step3.png)
4. **Install the Add-on:** Press `INSTALL` to permanently install the RaspberryMatic Add-on in your Home Assistent system: ![](images/ha/ha-addon-step4.png)
5. **Install to sidebar, disable protection mode and start Add-on:** As soon as the add-on is installed, buttons will appear in the Add-on info page. Click on `Show in sidebar` to be able to directly access the RaspberryMatic WebUI from within the Home Assistant user interface. Furthermore, make sure you disable the `protection mode` so that the add-on is able to access the necessary system resources to work correctly. Afterwards, press `START` to actually start RaspberryMatic. After starting it, you can view the progress of the startup in the `Log` tab of the Add-on info page. ![](images/ha/ha-addon-step5.png)
6. **Configure additional API ports:** If you would like to configure network access to the standard API network ports RaspberryMatic provides to access and query configures HomeMatic/homematicIP devices you can do so by switching to the `Configuration` tab on the add-on info page: ![](images/ha/ha-addon-step6.png)
7. **Access to CCU WebUI:** After startup of the RaspberryMatic add-on you can press on the `RaspberryMatic` entry in the sidebar of the Home Assistant user interface to access the standard CCU WebUI: ![](images/ha/ha-addon-step7.png)

After having performed the above steps you can now add or configure your HomeMatic/homematicIP devices in a similar way like you would do with a real RaspberryMatic system. Thus, you should be able to import and existing configuration, start to teach-in HomeMatic/homematicIP devices (depending on the RF/Wired hardware you are using), etc.

## Home Assistant Integration Setup
When the RaspberryMatic Add-on has been correctly installed and your embedded RaspberryMatic WebUI shows existing HomeMatic/homematicIP devices, you still have to setup the general [HomeMatic integration](https://www.home-assistant.io/integrations/homematic/). Only this step will then integrate the HomeMatic/homematicIP devices (which the RaspberryMatic Add-on shows) in the general Home Assistant user interface, thus making them usable within Home Assistant.

For this to happen, you have to add the following configuration entries to the `configuration.yaml` file in Home Assistant:

```yml
homematic:
  interfaces:
    rf:
      host: 5422eb72-raspberrymatic
      port: 2001
      resolvenames: json
      username: Admin
      password: 1234
    wired:
      host: 5422eb72-raspberrymatic
      port: 2000
      resolvenames: json
      username: Admin
      password: 1234
    hmip:
      host: 5422eb72-raspberrymatic
      port: 2010
      resolvenames: json
      username: Admin
      password: 1234
    groups:
      host: 5422eb72-raspberrymatic
      port: 9292
      resolvenames: json
      username: Admin
      password: 1234
      path: /groups
  hosts:
    raspberrymatic:
      host: 5422eb72-raspberrymatic
      username: Admin
      password: 1234
```

Please note, that the `5422eb72-raspberrymatic` hostname in this example should be replaced by the hostname of the RapberryMatic add-on installed in your Home Assistant. To identify the correct hostname, you can e.g. login to your RaspberryMatic system via SSH and then use `hostname` to query for the actual hostname. In addition, please make sure that you have setup the firewall rules in RaspberryMatic itself to either "relaxed mode" or that you added the IP address of the Home Assistant system itself to the allowed ip addresses section.
