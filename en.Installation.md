
# Installation

| Documentation 🇺🇸



Clone this wiki locally

After the necessary hardware and software requirements for the installation of RaspberryMatic have been checked and fulfilled, you can continue with the actual installation of RaspberryMatic using the following sections. The installation process differs depending on the hardware platform used, so that the installation for each hardware platform is explained separately in the following sections using step-by-step instructions.
# Quick Start

For those who are impatient or for advanced CCU/HomeMatic/Linux users, the following quick-start guide is intended to explain the basic steps that can be found in any hardware-based guide in a similar process to carry out the RaspberryMatic installation:

### ## When using a CCU3 hardware:

    Download the latest version as an archive under Releases .RaspberryMatic-X.XX.XX.YYYYMMDD-ccu3.tgz
    Log into the WebUI of the already started CCU3.
    Under Select Einstellungen -> Systemsteuerung -> Zentralen-Wartungthe downloaded *.tgzfile like a standard firmware update under Datei auswählenand then start the update via Hochladen.
    After that, RaspberryMatic should be installed on the CCU3 hardware and can be used.

### When using your own RaspberryPi/ELV-Charly or Tinkerboard:

    Download the latest version as an archive under ReleasesRaspberryMatic-X.XX.XX.YYYYMMDD-ZZZ.zip (ZZZ corresponds to the hardware platform used - rpiXor tinkerboard, for ELV-Charly you use rpi3)
    Unpack the archive accordingly using suitable archiving tools.
    Flash the file contained in the archive to a suitable SD card with at least 4 GB in size *.imgusing imaging tools such as " Etcher " or, if you are using a "Tinkerboard S", the image can also be transferred directly to the internal eMMC after connecting the Tinkerboard via USB .
    Insert the SD card into the RaspberryPi/ELV-Charly or Tinkerboard.
    Connect a suitable HomeMatic/homematicIP radio module via GPIO or USB.
    Then connect the RaspberryPi/ELV-Charly or Tinkerboard to the power supply and then RaspberryMatic should start up accordingly.

### When using a virtualization environment (vmWare ESXi, Proxmox, VirtualBox, etc.):

    Download the latest version as a file under ReleasesRaspberryMatic-X.XX.XX.YYYYMMDD.ova (do not *.zipuse the file!)
    Import the downloaded *.ovafile directly into the administration interface of the virtualization environment used and make the basic settings of the virtual RaspberryMatic VM in the subsequent dialogs.
    Connect a suitable HomeMatic/homematicIP radio module to the host machine via USB and have it passed on to the RaspberryMatic VM.
    Then start the VM and then RaspberryMatic should start up normally and be accessible via WebUI.

More detailed installation instructions for all supported platforms can be found in the following sections.
# Basic installation (hardware)

The following sections describe how to install and operate RaspberryMatic using dedicated hardware or how to put it into operation in a virtualization environment.

    CCU3
    ELV-Charly
    RaspberryPi
    ASUS Tinkerboard
    Intel NUC

# Basic Installation (Virtual)

In addition to the installations on real hardware, there is also the option of installing RaspberryMatic in modern virtualization environments such as vmWare ESXi, Proxmox, VirtualBox, Synology VMM, etc. as a virtual x86 machine and using it together with a suitable USB-based HomeMatic radio module . RaspberryMatic is *.ovareleased as a so-called archive that can be imported directly into the common virtualization solution with just a few clicks. This is to be described separately for each supported virtualization platform below:

    vmWare ESXi
    Proxmox Virtual Environment
    Oracle VirtualBox
    Synology Virtual Machine Manager
    QNAP Virtualization Station
    vmWare Workstation Player
    QEmu/KVM
    UNRAID
    XCP-ng/XenServer
    HyperV

# configuration takeover

If you have successfully completed the basic installation on your own hardware or in your virtualization environment and you already have a different or older CCU control center from the company eQ3/ELV, you can find out in the following sections how to take over your existing configuration.
## Transition from CCU3

Due to the extensive compatibility between the operating system/firmware used on the CCU3 and RaspberryMatic, manual adjustments are only necessary when switching from CCU3 firmware to RaspberryMatic if you switch directly from your CCU3 to a virtual RaspberryMatic system. More information about switching to a virtual RaspberryMatic can be found here.

If you have installed RaspberryMatic directly on your existing CCU3 hardware using the installation instructions, the configuration and installed CCU addons should have been automatically adopted and no further steps are necessary. If, on the other hand, you change from the CCU3 hardware to another ARM-based hardware (RaspberryPi, Tinkerboard), after the fresh basic installation on this new hardware, you can import the system backup ( *.sbk) previously exported via CCU3 WebUI into the new RaspberryMatic via WebUI. Further steps are then no longer necessary.
## Transition from CCU2

If you want to switch from an older CCU2 central unit with firmware version 2.x to RaspberryMatic, there are a few things to consider. If you have carried out the above basic installation steps on the new hardware or for the virtual RaspberryMatic and the new RaspberryMatic system works in principle and you can connect to the WebUI, you can start the data transfer from your old CCU2 (also LXCCU, YAHM, piVCCU2) as follows:

    If you want to switch to RaspberryMatic, you should first make sure that you are using the latest CCU2 firmware version before you start taking over the configuration ( *.sbkbackup) from your old CCU2 to RaspberryMatic. Otherwise there could be problems with the changeover if, for example, you switch from a very old CCU2 version directly to the current RaspberryMatic. A good approach here is to use a version of RaspberryMatic for the switch that comes closest to the current CCU2 firmware. For example, when using the CCU2 2.59.7 firmware, you should first update the 3.59.6.20211009 version for the changeover and then (if there were no problems) update to the current RaspberryMatic version.
    Log in to the old CCU2 using the WebUI and make Einstellungen->Systemsteuerung->Sicherheit->Backup erstellena backup ( *.sbk) of the current settings/configuration, etc. and keep it safe if the following points lead to an error.
    Make a note of all Einstellungen->Systemsteuerung->Zusatzsoftwarethe additional packages listed under (CCU addons), as these must later be installed manually in a RaspberryMatic-compatible version (after the configuration has been transferred to RaspberryMatic).
    Now go through Einstellungen->Systemsteuerung->Zusatzsoftwarethe list of additional packages/CCU addons and basically uninstall ALL , but exclude the following addons from this, otherwise their configuration will also be deleted (these can then be installed again later under point 10 "on top of it"):
        CUxD
        JP HB Devices addon
        HB-TM-Devices-AddOn
    Einstellungen->Systemsteuerung->Sicherheit->BackupCreate a backup ( ) again under Create *.sbkand store it temporarily.
    Now shut down the old CCU2 and completely disconnect it from the power supply ( must not run parallel to RaspberryMatic! ).
    Completely delete the browser cache of the currently used browser, then restart the web browser.
    Log in to the new RaspberryMatic using WebUI and import it to Einstellungen->Systemsteuerung->Sicherheit->Backup einspielenthe last saved backup (without additional software/addons).
    After the restart caused by importing the backup, you should reconnect to the RaspberryMatic WebUI and first Einstellungen->Systemsteuerung->Zeit-/Positionseinstellungen->NTP-Serverenter the following NTP server character string:

    0.de.pool.ntp.org 1.de.pool.ntp.org 2.de.pool.ntp.org 3.de.pool.ntp.org

    This ensures that after the next reboot a valid NTP server is entered from which the current time can be obtained when booting.
    Now you can go through the addon list noted in step 3 via the WebUI and install all addons in the respective RaspberryMatic compatible version to restore the previous functions.
    As a last step, RaspberryMatic should restart again and then the WebUI with the old password/login data and all HomeMatic devices, programs, etc. should be available again. If, contrary to expectations, this does not work, you can now restore the first backup (before deinstalling add-ons) in your old installation and you should find the old status again. Please also note that, depending on the existing programming in your CCU, there may be an increased duty cycle (ie radio load) when starting up and you sometimes have to wait >1h until communication problems with certain HomeMatic devices disappear.

### Transition from CCU1

If you still have old CCU1 hardware and would now like to make the big leap from your CCU1 to RaspberryMatic, the same/similar process applies in principle as when switching from a CCU2 . In addition, it is important that you first have your CCU1 system backup ( *.sbk) installed in the last 2.xx RaspberryMatic version before switching to the latest 3.xx RaspberryMatic version. So: you should first install the last RaspberryMatic version released as 2.xx version ( 2.35.16.20180826 ), then take over your CCU1 backup in it, and then update this 2.xx version of RaspberryMatic to the latest 3.xx version .
### Switch to virtual RaspberryMatic

If you want to switch either from your older CCU2/CCU3 control center or from a hardware-based RaspberryMatic system directly to a virtual RaspberryMatic system, you can proceed as follows:

    First, you should use the basic installation instructions in your respective virtualization environment to ensure that the new virtual RaspberryMatic boots properly and that the WebUI is accessible accordingly.
    Then you should create and download a corresponding system backup in your old installation/headquarters Einstellungen->Systemsteuerung->Sicherheit->Backup(*.sbk).
    Now go through Einstellungen->Systemsteuerung->Zusatzsoftwarethe list of additional packages/CCU addons and basically uninstall ALL , but exclude the following addons from this, otherwise their configuration will also be deleted (these can then be installed again later under point 10 "on top of it"):
        CUxD
        JP HB Devices addon
        HB-TM-Devices-AddOn
    Then create another/new system backup ( *.sbk) and keep it temporarily.
    Now you should deactivate the old CCU central unit or disconnect it from the power supply, as you should not have two CCU central units with the same configuration running in parallel in your environment.
    If you have not already connected a USB-based radio module (HB-RF-USB, HmIP-RFUSB, HM-CFG-USB2) to your virtual RaspberryMatic system, you should now do so according to the installation instructions for your virtualization environment.
    Log into the WebUI of the virtual RaspberryMatic system and restore the system backup (without CCU add-ons) accordingly.
    As a last step, you should then manually reinstall all previously manually uninstalled CCU add-ons. It should be noted here that the compatibility of the CCU addons or x86 of a virtual RaspberryMatic should be checked beforehand.
    Finally, the new, virtual RaspberryMatic system should be restarted with all installed CCU add-ons. Please also note that, depending on the existing programming in your CCU, there may be an increased duty cycle (ie radio load) when starting up and you sometimes have to wait >1h until communication problems with certain HomeMatic devices disappear.
