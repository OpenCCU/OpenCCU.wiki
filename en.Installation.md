<div class="markdown-body">
                <p>After the necessary hardware and software for the installation of <em>RaspberryMatic have been </em>requirements checked and fulfilled accordingly, you can continue with the actual installation of RaspberryMatic using the following sections. The installation process differs from the hardware platform used, so that the installation for each hardware platform is explained separately using step-by-step instructions in the following sections. </p>
<h2>
<a id="user-content-schnellstart" class="anchor" href="#schnellstart" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M7.775 3.275a.75.75 0 001.06 1.06l1.25-1.25a2 2 0 112.83 2.83l-2.5 2.5a2 2 0 01-2.83 0 .75.75 0 00-1.06 1.06 3.5 3.5 0 004.95 0l2.5-2.5a3.5 3.5 0 00-4.95-4.95l-1.25 1.25zm-4.69 9.64a2 2 0 010-2.83l2.5-2.5a2 2 0 012.83 0 .75.75 0 001.06-1.06 3.5 3.5 0 00-4.95 0l-2.5 2.5a3.5 3.5 0 004.95 4.95l1.25-1.25a.75.75 0 00-1.06-1.06l-1.25 1.25a2 2 0 01-2.83 0z"></path></svg></a>Quick Start </h2>
<p>For the impatient or for already advanced CCU / HomeMatic / Linux users, the following quick start guide should explain the basic steps that can be found in every hardware-based guide in a similar process to carry out the RaspberryMatic installation: </p>
<p><strong>When using a CCU3 hardware: </strong></p>
<ol>
<li>Under <a href="https://github.com/jens-maus/RaspberryMatic/releases/latest">Releases </a>the latest version as <code>RaspberryMatic-X.XX.XX.YYYYMMDD-ccu3.tgz</code>Download archive. </li>
<li>Log into the WebUI of the CCU3 that has already started. </li>
<li>Under <code>Einstellungen -&gt; Systemsteuerung -&gt; Zentralen-Wartung</code>the downloaded <code>*.tgz</code>File like a standard firmware update under <code>Datei auswählen</code>select and then the update via <code>Hochladen</code>start. </li>
<li>Then RaspberryMatic should be installed on the CCU3 hardware and can be used. </li>
</ol>
<p><strong>When using your own RaspberryPi / ELV-Charly or Tinkerboard: </strong></p>
<ol>
<li>Under <a href="https://github.com/jens-maus/RaspberryMatic/releases/latest">Releases </a>the latest version as <code>RaspberryMatic-X.XX.XX.YYYYMMDD-ZZZ.zip</code>Download archive (ZZZ corresponds to the hardware platform used - <code>rpiX</code>or. <code>tinkerboard</code>, for ELV-Charly one uses <code>rpi3</code>) </li>
<li>Unpack the archive accordingly using suitable archiving tools. </li>
<li>The one contained in the archive <code>*.img</code>Flash the file using imaging tools such as " <a href="https://www.balena.io/etcher/" rel="nofollow">Etcher </a>" on a suitable SD card with a size of at least 4 GB or, if a "Tinkerboard S" is used, the image can also be transferred directly to the internal eMMC via USB after connecting the Tinkerboard. </li>
<li>Insert the SD card into the RaspberryPi / ELV-Charly or Tinkerboard. </li>
<li>Connect a suitable HomeMatic / homematicIP radio module via GPIO or USB. </li>
<li>Then connect the RaspberryPi / ELV-Charly or Tinkerboard to the power and then RaspberryMatic should start up accordingly. </li>
</ol>
<p><strong>When using a virtualization environment (vmWare ESXi, Proxmox, VirtualBox, etc.): </strong></p>
<ol>
<li>Under <a href="https://github.com/jens-maus/RaspberryMatic/releases/latest">Releases </a>the latest version as <code>RaspberryMatic-X.XX.XX.YYYYMMDD.ova</code>Download file (not the <code>*.zip</code>Use file!) </li>
<li>In the administration interface of the virtualization environment used, the downloaded <code>*.ova</code>Import the file directly and make the basic settings of the virtual RaspberryMatic VM in the subsequent dialogs. </li>
<li>Connect a suitable HomeMatic / homematicIP radio module to the host machine via USB and have it passed through to the RaspberryMatic VM. </li>
<li>Then start the VM and then RaspberryMatic should start up normally and be accessible via WebUI. </li>
</ol>
<p>More detailed installation instructions for all supported platforms can be found in the following sections. </p>
<h2>
<a id="user-content-grundinstallation-hardware" class="anchor" href="#grundinstallation-hardware" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M7.775 3.275a.75.75 0 001.06 1.06l1.25-1.25a2 2 0 112.83 2.83l-2.5 2.5a2 2 0 01-2.83 0 .75.75 0 00-1.06 1.06 3.5 3.5 0 004.95 0l2.5-2.5a3.5 3.5 0 00-4.95-4.95l-1.25 1.25zm-4.69 9.64a2 2 0 010-2.83l2.5-2.5a2 2 0 012.83 0 .75.75 0 001.06-1.06 3.5 3.5 0 00-4.95 0l-2.5 2.5a3.5 3.5 0 004.95 4.95l1.25-1.25a.75.75 0 00-1.06-1.06l-1.25 1.25a2 2 0 01-2.83 0z"></path></svg></a>Basic installation (Hardware) </h2>
<p>The following sections describe how to install and operate RaspberryMatic using dedicated hardware or how to commission it in a virtualization environment. </p>
<ul>
<li><a href="Installation-CCU3">CCU3 </a></li>
<li><a href="Installation-ELV-Charly">ELV-Charly </a></li>
<li><a href="Installation-RaspberryPi">RaspberryPi </a></li>
<li><a href="Installation-Tinkerboard">ASUS Tinkerboard </a></li>
<li><a href="Installation-IntelNUC">Intel NUC </a></li>
</ul>
<h2>
<a id="user-content-grundinstallation-virtuell" class="anchor" href="#grundinstallation-virtuell" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M7.775 3.275a.75.75 0 001.06 1.06l1.25-1.25a2 2 0 112.83 2.83l-2.5 2.5a2 2 0 01-2.83 0 .75.75 0 00-1.06 1.06 3.5 3.5 0 004.95 0l2.5-2.5a3.5 3.5 0 00-4.95-4.95l-1.25 1.25zm-4.69 9.64a2 2 0 010-2.83l2.5-2.5a2 2 0 012.83 0 .75.75 0 001.06-1.06 3.5 3.5 0 00-4.95 0l-2.5 2.5a3.5 3.5 0 004.95 4.95l1.25-1.25a.75.75 0 00-1.06-1.06l-1.25 1.25a2 2 0 01-2.83 0z"></path></svg></a>Basic installation (Virtual) </h2>
<p>In addition to the installations on real hardware, there is also the possibility of installing RaspberryMatic in modern virtualization environments such as vmWare ESXi, Proxmox, VirtualBox, Synology VMM, etc. as a virtual x86 machine and using it together with a suitable <a href="Einleitung#vorraussetzungen">USB-based HomeMatic radio module </a>. RaspberryMatic is used as a so-called <code>*.ova</code>Archive brought out that can be imported directly into common virtualization solutions with just a few clicks.  This is to be described separately for each supported virtualization platform below: </p>
<ul>
<li><a href="Installation-vmWare-ESXi">vmWare ESXi </a></li>
<li><a href="Installation-Proxmox-VE">Proxmox Virtual Environment </a></li>
<li><a href="Installation-VirtualBox">Oracle VirtualBox </a></li>
<li><a href="Installation-Synology-VMM">Synology Virtual Machine Manager </a></li>
<li><a href="Installation-QNAP-VirtualizationStation">QNAP VirtualizationStation </a></li>
<li><a href="Installation-vmWare-Workstation-Player">vmWare Workstation Player </a></li>
<li><a href="Installation-QEmu">QEmu/KVM </a></li>
<li><a href="Installation-HyperV">HyperV </a></li>
</ul>
<h2>
<a id="user-content-konfigurationsübernahme" class="anchor" href="#konfigurations%C3%BCbernahme" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M7.775 3.275a.75.75 0 001.06 1.06l1.25-1.25a2 2 0 112.83 2.83l-2.5 2.5a2 2 0 01-2.83 0 .75.75 0 00-1.06 1.06 3.5 3.5 0 004.95 0l2.5-2.5a3.5 3.5 0 00-4.95-4.95l-1.25 1.25zm-4.69 9.64a2 2 0 010-2.83l2.5-2.5a2 2 0 012.83 0 .75.75 0 001.06-1.06 3.5 3.5 0 00-4.95 0l-2.5 2.5a3.5 3.5 0 004.95 4.95l1.25-1.25a.75.75 0 00-1.06-1.06l-1.25 1.25a2 2 0 01-2.83 0z"></path></svg></a>Configuration transfer </h2>
<p>If you have successfully completed the basic installation on your own hardware or in your virtualization environment and you already have a different or older CCU control center from the company eQ3 / ELV, you can find out in the following sections how to adopt your existing configuration. </p>
<h3>
<a id="user-content-umstieg-von-ccu3" class="anchor" href="#umstieg-von-ccu3" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M7.775 3.275a.75.75 0 001.06 1.06l1.25-1.25a2 2 0 112.83 2.83l-2.5 2.5a2 2 0 01-2.83 0 .75.75 0 00-1.06 1.06 3.5 3.5 0 004.95 0l2.5-2.5a3.5 3.5 0 00-4.95-4.95l-1.25 1.25zm-4.69 9.64a2 2 0 010-2.83l2.5-2.5a2 2 0 012.83 0 .75.75 0 001.06-1.06 3.5 3.5 0 00-4.95 0l-2.5 2.5a3.5 3.5 0 004.95 4.95l1.25-1.25a.75.75 0 00-1.06-1.06l-1.25 1.25a2 2 0 01-2.83 0z"></path></svg></a>Switching from CCU3 </h3>
<p>Due to the extensive compatibility between the operating system / firmware used on the CCU3 and RaspberryMatic, when switching from CCU3 firmware to RaspberryMatic, manual adjustments are generally only necessary if you switch directly from your CCU3 to a virtual RaspberryMatic system. More information about switching to a virtual RaspberryMatic can <a href="Installation#umstieg-zu-virtuellem-raspberryMatic">be </a>found here. </p>
<p>If you have using the <a href="Installation-CCU3">installed installation </a>RaspberryMatic directly on your existing CCU3 hardware instructions, the configuration including the installed CCU add-ons should have been adopted automatically and no further steps are necessary. If, on the other hand, you change from the CCU3 hardware to another ARM-based hardware (RaspberryPi, Tinkerboard), after the fresh basic installation on this new hardware, you can use the system backup previously exported via CCU3 WebUI ( <code>*.sbk</code>) into the new RaspberryMatic via WebUI.  Further steps are then no longer necessary. </p>
<h3>
<a id="user-content-umstieg-von-ccu2" class="anchor" href="#umstieg-von-ccu2" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M7.775 3.275a.75.75 0 001.06 1.06l1.25-1.25a2 2 0 112.83 2.83l-2.5 2.5a2 2 0 01-2.83 0 .75.75 0 00-1.06 1.06 3.5 3.5 0 004.95 0l2.5-2.5a3.5 3.5 0 00-4.95-4.95l-1.25 1.25zm-4.69 9.64a2 2 0 010-2.83l2.5-2.5a2 2 0 012.83 0 .75.75 0 001.06-1.06 3.5 3.5 0 00-4.95 0l-2.5 2.5a3.5 3.5 0 004.95 4.95l1.25-1.25a.75.75 0 00-1.06-1.06l-1.25 1.25a2 2 0 01-2.83 0z"></path></svg></a>Switching from CCU2 </h3>
<p>If you want to switch from an older CCU2 control unit with firmware version 2.x to RaspberryMatic, there are a few things to consider.  If you have carried out the above basic installation steps on the new hardware or for the virtual RaspberryMatic and the new RaspberryMatic system works in principle and you can connect to the WebUI, you can access the data transfer from your old CCU2 (also LXCCU, YAHM, piVCCU2) as follows: </p>
<ol>
<li>If you want to take over the data from a CCU2 / LXCCU / YAHM / piVCCU2, you should make sure that you use the latest CCU2 firmware and a firmware version before you start taking over the configuration from your old CCU2 to RaspberryMatic.  Otherwise, there could be certain problems with the switch if you also use the latest RaspberryMatic version. </li>
<li>Log in to the old CCU2 using the WebUI and go to <code>Einstellungen-&gt;Systemsteuerung-&gt;Sicherheit-&gt;Backup erstellen</code>a backup ( <code>*.sbk</code>) of the current settings / configuration, etc. and keep them safe if the following points lead to an error. </li>
<li>All under <code>Einstellungen-&gt;Systemsteuerung-&gt;Zusatzsoftware</code>Note the listed additional packages (CCU add-ons) as these have to be installed manually in a RaspberryMatic-compatible version later (after the configuration has been transferred to RaspberryMatic). </li>
<li>Well under <code>Einstellungen-&gt;Systemsteuerung-&gt;Zusatzsoftware</code>go through the list of additional packages / CCU add-ons and basically <strong>ALL </strong>uninstall , but exclude the following add-ons from this, as otherwise their configuration will also be deleted (these can later be installed "over" under point 10):
 <ul>
<li><a href="https://github.com/jens-maus/cuxd">CUxD </a></li>
<li><a href="https://github.com/jp112sdl/JP-HB-Devices-addon">JP-HB-Devices-addon </a></li>
<li><a href="https://github.com/TomMajor/SmartHome/tree/master/HB-TM-Devices-AddOn">HB-TM-Devices-AddOn </a></li>
</ul>
</li>
<li>Again under <code>Einstellungen-&gt;Systemsteuerung-&gt;Sicherheit-&gt;Backup</code>create a backup ( <code>*.sbk</code>) and keep it temporarily. </li>
<li>Now shut down the old CCU2 and completely disconnect it from the power ( <em>must not run parallel to the RaspberryMatic! </em>). </li>
<li>Completely delete the browser cache of the browser currently in use, then restart the web browser. </li>
<li>Log in to the new RaspberryMatic using the WebUI and go to <code>Einstellungen-&gt;Systemsteuerung-&gt;Sicherheit-&gt;Backup einspielen</code>Import the last saved backup (without additional software / add-ons). </li>
<li>After the restart, which was carried out by the backup, you should reconnect with the RaspberryMatic WebUI and first under <code>Einstellungen-&gt;Systemsteuerung-&gt;Zeit-/Positionseinstellungen-&gt;NTP-Server</code>enter the following NTP server string:
 <div class="snippet-clipboard-content position-relative"><pre><code>0.de.pool.ntp.org 1.de.pool.ntp.org 2.de.pool.ntp.org 3.de.pool.ntp.org
</code></pre><div class="zeroclipboard-container position-absolute right-0 top-0">
    <clipboard-copy aria-label="Copy" class="ClipboardButton btn js-clipboard-copy m-2 p-0 tooltipped-no-delay" data-copy-feedback="Copied!" data-tooltip-direction="w" value="0.de.pool.ntp.org 1.de.pool.ntp.org 2.de.pool.ntp.org 3.de.pool.ntp.org
" tabindex="0" role="button">
      <svg aria-hidden="true" viewBox="0 0 16 16" version="1.1" data-view-component="true" height="16" width="16" class="octicon octicon-clippy js-clipboard-clippy-icon m-2">
    <path fill-rule="evenodd" d="M5.75 1a.75.75 0 00-.75.75v3c0 .414.336.75.75.75h4.5a.75.75 0 00.75-.75v-3a.75.75 0 00-.75-.75h-4.5zm.75 3V2.5h3V4h-3zm-2.874-.467a.75.75 0 00-.752-1.298A1.75 1.75 0 002 3.75v9.5c0 .966.784 1.75 1.75 1.75h8.5A1.75 1.75 0 0014 13.25v-9.5a1.75 1.75 0 00-.874-1.515.75.75 0 10-.752 1.298.25.25 0 01.126.217v9.5a.25.25 0 01-.25.25h-8.5a.25.25 0 01-.25-.25v-9.5a.25.25 0 01.126-.217z"></path>
</svg>
      <svg aria-hidden="true" viewBox="0 0 16 16" version="1.1" data-view-component="true" height="16" width="16" class="octicon octicon-check js-clipboard-check-icon color-text-success d-none m-2">
    <path fill-rule="evenodd" d="M13.78 4.22a.75.75 0 010 1.06l-7.25 7.25a.75.75 0 01-1.06 0L2.22 9.28a.75.75 0 011.06-1.06L6 10.94l6.72-6.72a.75.75 0 011.06 0z"></path>
</svg>
    </clipboard-copy>
  </div></div>
This ensures that a valid NTP server is entered after the next reboot, from which the current time can be obtained when booting. </li>
<li>Now you can go through the addon list noted in step 3 via the WebUI and all addons in the respective <a href="Administration#ccu-addons--zusatzsoftware">RaspberryMatic compatible version </a>install in order to restore the previous functions. </li>
<li>As a last step, RaspberryMatic should restart again and then the WebUI with the old password / login data and all HomeMatic devices, programs, etc. should be available again.  If, contrary to expectations, this does not work, you can now restore the first backup (before uninstalling add-ons) in your old installation and you should find the old version again.  Please also note that, depending on the existing programming in your CCU, there may be an increased duty cycle (ie radio load) when booting up and you sometimes have to wait&gt; 1h until communication disruptions to certain HomeMatic devices disappear. </li>
</ol>
<h3>
<a id="user-content-umstieg-von-ccu1" class="anchor" href="#umstieg-von-ccu1" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M7.775 3.275a.75.75 0 001.06 1.06l1.25-1.25a2 2 0 112.83 2.83l-2.5 2.5a2 2 0 01-2.83 0 .75.75 0 00-1.06 1.06 3.5 3.5 0 004.95 0l2.5-2.5a3.5 3.5 0 00-4.95-4.95l-1.25 1.25zm-4.69 9.64a2 2 0 010-2.83l2.5-2.5a2 2 0 012.83 0 .75.75 0 001.06-1.06 3.5 3.5 0 00-4.95 0l-2.5 2.5a3.5 3.5 0 004.95 4.95l1.25-1.25a.75.75 0 00-1.06-1.06l-1.25 1.25a2 2 0 01-2.83 0z"></path></svg></a>Switching from CCU1 </h3>
<p>If you still have old CCU1 hardware and now want to take the big leap from your CCU1 to RaspberryMatic, the same / similar process applies as when <a href="Installation#umstieg-von-ccu2">switching from a CCU2 </a>. In addition, it is important that you first have your CCU1 system backup before switching to the latest 3.xx RaspberryMatic version ( <code>*.sbk</code>) into the last 2.xx RaspberryMatic version. This means: you should first install the last RaspberryMatic version released as 2.xx version ( <a href="https://github.com/jens-maus/RaspberryMatic/releases/tag/2.35.16.20180826">2.35.16.20180826 </a>), then take over your CCU1 backup in it, and then update this 2.xx version of RaspberryMatic to the latest 3.xx version . </p>
<h3>
<a id="user-content-umstieg-zu-virtuellem-raspberrymatic" class="anchor" href="#umstieg-zu-virtuellem-raspberrymatic" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M7.775 3.275a.75.75 0 001.06 1.06l1.25-1.25a2 2 0 112.83 2.83l-2.5 2.5a2 2 0 01-2.83 0 .75.75 0 00-1.06 1.06 3.5 3.5 0 004.95 0l2.5-2.5a3.5 3.5 0 00-4.95-4.95l-1.25 1.25zm-4.69 9.64a2 2 0 010-2.83l2.5-2.5a2 2 0 012.83 0 .75.75 0 001.06-1.06 3.5 3.5 0 00-4.95 0l-2.5 2.5a3.5 3.5 0 004.95 4.95l1.25-1.25a.75.75 0 00-1.06-1.06l-1.25 1.25a2 2 0 01-2.83 0z"></path></svg></a>Switch to virtual RaspberryMatic </h3>
<p>If you want to switch either from your older CCU2 / CCU3 control center or from a hardware-based RaspberryMatic system directly to a virtual RaspberryMatic system, you can proceed as follows: </p>
<ol>
<li>First, you should use the <a href="Installation#grundinstallation-virtuell">basic installation </a>instructions in your respective virtualization environment to ensure that the new virtual RaspberryMatic boots up properly and that the WebUI is accessible accordingly. </li>
<li>Then you should have a corresponding system backup in your old installation / headquarters <code>Einstellungen-&gt;Systemsteuerung-&gt;Sicherheit-&gt;Backup</code>create and download (* .sbk). </li>
<li>Well under <code>Einstellungen-&gt;Systemsteuerung-&gt;Zusatzsoftware</code>go through the list of additional packages / CCU add-ons and basically <strong>ALL </strong>uninstall , but exclude the following add-ons from this, as otherwise their configuration will also be deleted (these can later be installed "over" under point 10):
 <ul>
<li><a href="https://github.com/jens-maus/cuxd">CUxD </a></li>
<li><a href="https://github.com/jp112sdl/JP-HB-Devices-addon">JP-HB-Devices-addon </a></li>
<li><a href="https://github.com/TomMajor/SmartHome/tree/master/HB-TM-Devices-AddOn">HB-TM-Devices-AddOn </a></li>
</ul>
</li>
<li>Then you create another / new system backup ( <code>*.sbk</code>) and keeps it temporarily. </li>
<li>Now you should deactivate the old CCU central unit or take it off the power, since you should not let two CCU central units with the same configuration run in parallel in your environment. </li>
<li>If you have not already connected a USB-based radio module (HB-RF-USB, HmIP-RFUSB, HM-CFG-USB2) to your virtual RaspberryMatic system, you should now do this according to the installation instructions for your virtualization environment. </li>
<li>Log into the WebUI of the virtual RaspberryMatic system and restore the system backup (without CCU add-ons) accordingly. </li>
<li>As a last step, you should then manually reinstall all previously manually uninstalled CCU add-ons.  Please note that you should check the compatibility of the CCU add-ons or x86 of a virtual RaspberryMatic beforehand. </li>
<li>Finally, the new, virtual RaspberryMatic system, with all installed CCU add-ons, should be finally restarted.  Please also note that, depending on the existing programming in your CCU, there may be an increased duty cycle (ie radio load) when booting up and you sometimes have to wait&gt; 1h until communication disruptions to certain HomeMatic devices disappear. </li>
</ol>
              </div>