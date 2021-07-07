<div class="markdown-body">
                <p>In <em>RaspberryMatic </em>is an alternative, open source-based operating system for commercially developed <em>CCU 3 </em>or <em>ELV Charly </em>centers on the use of Automatic Home / BidCoS-RF or homematicIP hardware of the group EQ3 / ELV. RaspberryMatic has set itself the goal of not only providing the complete range of functions of a so-called <em>HomeMatic CCU SmartHome control center </em>for cloud-free use of HomeMatic devices for freely available single-board computers (SBC) such as the RaspberryPi, ASUS Tinkerboard or as a virtualized variant for modern virtualization environments (e.g. vmWare ESXi, Proxmox, VirtualBox) do. It has also set itself the goal of bringing improvements or bug fixes on various levels (WebUI, Linux operating system, etc.) that are not (yet) available in the original CCU firmware of eQ3 / ELV. </p>
<p>For communication with HomeMatic devices, RaspberryMatic makes use of the fact that, for a number of years now, eQ3 / ELV has not only used USB-based radio / communication hardware (HmIP-RFUSB, HM-CFG-USB) but also GPIO-based radio modules (RPI-RF-MOD , HM-MOD-RPI-PCB), which can be plugged directly into the GPIO interface of an SBC and can be used for communication with BidCos-RF (HmRF) and / or homematicIP (HmIP) components.  Furthermore, these can also be connected using suitable GPIO adapter boards such as HB-RF-USB / HB-RF-USB-2 via USB and thus also allow use as a virtual machine under a virtualization environment such as vmWare ESXi. </p>
<p>RaspberryMatic is distributed in the form of complete images (* .img or * .ova), which can be used with suitable tools (e.g. etcher) on a microSD card, USB stick / hard drive, eMMC or as a complete virtual machine and thus is used as an independent operating system for communication / control / configuration of HomeMatic components.  It follows the approach of a completely independent distribution and does not require any host operating system such as Raspbian / Debian.  This has a number of advantages that increase stability and performance - but also has the disadvantage that third-party software (such as ioBroker, apache, mysql, etc.) can only be operated on the same system via the integrated "CCU-Addon" system can.  In this respect, RaspberryMatic claims to be a full operating system replacement for a CCU central unit and not to expand an existing Linux system with the functionality of a CCU central unit. </p>
<h2>
<a id="user-content-vorraussetzungen" class="anchor" href="#vorraussetzungen" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M7.775 3.275a.75.75 0 001.06 1.06l1.25-1.25a2 2 0 112.83 2.83l-2.5 2.5a2 2 0 01-2.83 0 .75.75 0 00-1.06 1.06 3.5 3.5 0 004.95 0l2.5-2.5a3.5 3.5 0 00-4.95-4.95l-1.25 1.25zm-4.69 9.64a2 2 0 010-2.83l2.5-2.5a2 2 0 012.83 0 .75.75 0 001.06-1.06 3.5 3.5 0 00-4.95 0l-2.5 2.5a3.5 3.5 0 004.95 4.95l1.25-1.25a.75.75 0 00-1.06-1.06l-1.25 1.25a2 2 0 01-2.83 0z"></path></svg></a>Requirements </h2>
<p>RaspberryMatic can currently be installed on the following commercially available complete hardware (computer + HomeMatic communication module): </p>
<ul>
<li><a href="Installation-CCU3">CCU3 </a></li>
<li><a href="Installation-ELV-Charly">ELV-Charly </a></li>
</ul>
<p>or install it on the following self-assembled SBC / communication hardware or under the following virtualization environments: </p>
<ol>
<li>
<p>Hardware/Virtualisierungsumgebung: </p>
<ul>
<li>
<p><em>Hardware </em>: </p>
<ul>
<li><a href="Installation-RaspberryPi">RaspberryPi </a></li>
<li><a href="Installation-Tinkerboard">ASUS Tinkerboard </a></li>
<li><a href="Installation-IntelNUC">Intel NUC </a></li>
</ul>
</li>
<li>
<p><em>Virtualization environment </em>: </p>
<ul>
<li><a href="Installation-vmWare-ESXi">vmWare ESXi </a></li>
<li><a href="Installation-Proxmox-VE">Proxmox Virtual Environment </a></li>
<li><a href="Installation-VirtualBox">Oracle VirtualBox </a></li>
<li><a href="Installation-Synology-VMM">Synology Virtual Machine Manager </a></li>
<li><a href="Installation-QNAP-VirtualizationStation">QNAP VirtualizationStation </a></li>
<li><a href="Installation-vmWare-Workstation-Player">vmWare Workstation Player </a></li>
<li><a href="Installation-QEmu">QEmu/KVM </a></li>
<li><a href="Installation-HyperV">HyperV </a></li>
<li><a href="Installation-Docker-OCI">Docker/OCI </a></li>
<li><a href="Installation-Kubernetes">Governors / K8s </a></li>
<li><a href="Installation-HomeAssistant">Home Assistant Add-on </a></li>
</ul>
</li>
</ul>
</li>
<li>
<p>A microSD / USB stick / SSD / eMMC or virtual hard disk size of at least 8 GB. </p>
</li>
<li>
<p>In order to enable communication with HomeMatic / BidCos-RF / homematicIP or HomeMatic-Wired / homematicIP-Wired devices from the company eQ3 / ELV, one or a combination of the following radio / wired access hardware must be used: </p>
<p><strong>RF-/Funkmodule: </strong></p>
<table role="table">
<thead>
<tr>
<th></th>
<th></th>
<th align="center">HomeMatic <br>Funk </th>
<th align="center">homematicIP <br>Funk </th>
<th align="center">HomeMatic <br>Wired </th>
<th align="center">homematicIP <br>Wired </th>
</tr>
</thead>
<tbody>
<tr>
<td><a href="https://www.elv.de/homematic-funk-modulplatine-fuer-raspberry-pi-3-rpi-rf-mod-komplettbausatz.html" rel="nofollow">RPI-RF-MOD </a></td>
<td>GPIO Radio Module HAT </td>
<td align="center"><img class="emoji" title=":heavy_check_mark:" alt=":heavy_check_mark:" src="https://camo.githubusercontent.com/bf2f3b385cdfd8be9c670a2b1e7a7de8b1dd306d9f2acc3ffa0874fc2f5127b9/68747470733a2f2f6769746875622e6769746875626173736574732e636f6d2f696d616765732f69636f6e732f656d6f6a692f756e69636f64652f323731342e706e67" data-canonical-src="https://github.githubassets.com/images/icons/emoji/unicode/2714.png" width="20" height="20" align="absmiddle"></td>
<td align="center"><img class="emoji" title=":heavy_check_mark:" alt=":heavy_check_mark:" src="https://camo.githubusercontent.com/bf2f3b385cdfd8be9c670a2b1e7a7de8b1dd306d9f2acc3ffa0874fc2f5127b9/68747470733a2f2f6769746875622e6769746875626173736574732e636f6d2f696d616765732f69636f6e732f656d6f6a692f756e69636f64652f323731342e706e67" data-canonical-src="https://github.githubassets.com/images/icons/emoji/unicode/2714.png" width="20" height="20" align="absmiddle"></td>
<td align="center">
<img class="emoji" title=":heavy_check_mark:" alt=":heavy_check_mark:" src="https://camo.githubusercontent.com/bf2f3b385cdfd8be9c670a2b1e7a7de8b1dd306d9f2acc3ffa0874fc2f5127b9/68747470733a2f2f6769746875622e6769746875626173736574732e636f6d2f696d616765732f69636f6e732f656d6f6a692f756e69636f64652f323731342e706e67" data-canonical-src="https://github.githubassets.com/images/icons/emoji/unicode/2714.png" width="20" height="20" align="absmiddle"><br><sub>+ HMW-LGW </sub>
</td>
<td align="center">
<img class="emoji" title=":heavy_check_mark:" alt=":heavy_check_mark:" src="https://camo.githubusercontent.com/bf2f3b385cdfd8be9c670a2b1e7a7de8b1dd306d9f2acc3ffa0874fc2f5127b9/68747470733a2f2f6769746875622e6769746875626173736574732e636f6d2f696d616765732f69636f6e732f656d6f6a692f756e69636f64652f323731342e706e67" data-canonical-src="https://github.githubassets.com/images/icons/emoji/unicode/2714.png" width="20" height="20" align="absmiddle"><br><sub>+ HmIPW-DRAP </sub>
</td>
</tr>
<tr>
<td><a href="http://www.elv.de/homematic-funkmodul-fuer-raspberry-pi-bausatz.html" rel="nofollow">HM-MOD-RPI-PCB </a></td>
<td>GPIO Radio Module HAT </td>
<td align="center"><img class="emoji" title=":heavy_check_mark:" alt=":heavy_check_mark:" src="https://camo.githubusercontent.com/bf2f3b385cdfd8be9c670a2b1e7a7de8b1dd306d9f2acc3ffa0874fc2f5127b9/68747470733a2f2f6769746875622e6769746875626173736574732e636f6d2f696d616765732f69636f6e732f656d6f6a692f756e69636f64652f323731342e706e67" data-canonical-src="https://github.githubassets.com/images/icons/emoji/unicode/2714.png" width="20" height="20" align="absmiddle"></td>
<td align="center"><img class="emoji" title=":heavy_check_mark:" alt=":heavy_check_mark:" src="https://camo.githubusercontent.com/bf2f3b385cdfd8be9c670a2b1e7a7de8b1dd306d9f2acc3ffa0874fc2f5127b9/68747470733a2f2f6769746875622e6769746875626173736574732e636f6d2f696d616765732f69636f6e732f656d6f6a692f756e69636f64652f323731342e706e67" data-canonical-src="https://github.githubassets.com/images/icons/emoji/unicode/2714.png" width="20" height="20" align="absmiddle"></td>
<td align="center">
<img class="emoji" title=":heavy_check_mark:" alt=":heavy_check_mark:" src="https://camo.githubusercontent.com/bf2f3b385cdfd8be9c670a2b1e7a7de8b1dd306d9f2acc3ffa0874fc2f5127b9/68747470733a2f2f6769746875622e6769746875626173736574732e636f6d2f696d616765732f69636f6e732f656d6f6a692f756e69636f64652f323731342e706e67" data-canonical-src="https://github.githubassets.com/images/icons/emoji/unicode/2714.png" width="20" height="20" align="absmiddle"><br><sub>+ HMW-LGW </sub>
</td>
<td align="center"><img class="emoji" title=":heavy_multiplication_x:" alt=":heavy_multiplication_x:" src="https://camo.githubusercontent.com/21ebe3b72bd8dfe217539b455e92121f906a4365c42e41b72ba2724d15e7a80e/68747470733a2f2f6769746875622e6769746875626173736574732e636f6d2f696d616765732f69636f6e732f656d6f6a692f756e69636f64652f323731362e706e67" data-canonical-src="https://github.githubassets.com/images/icons/emoji/unicode/2716.png" width="20" height="20" align="absmiddle"></td>
</tr>
<tr>
<td><a href="https://www.elv.de/elv-homematic-ip-rf-usb-stick-hmip-rfusb-fuer-alternative-steuerungsplattformen-arr-bausatz.html" rel="nofollow">HmIP-RFUSB </a></td>
<td>USB Radio Module Stick </td>
<td align="center"><img class="emoji" title=":heavy_multiplication_x:" alt=":heavy_multiplication_x:" src="https://camo.githubusercontent.com/21ebe3b72bd8dfe217539b455e92121f906a4365c42e41b72ba2724d15e7a80e/68747470733a2f2f6769746875622e6769746875626173736574732e636f6d2f696d616765732f69636f6e732f656d6f6a692f756e69636f64652f323731362e706e67" data-canonical-src="https://github.githubassets.com/images/icons/emoji/unicode/2716.png" width="20" height="20" align="absmiddle"></td>
<td align="center"><img class="emoji" title=":heavy_check_mark:" alt=":heavy_check_mark:" src="https://camo.githubusercontent.com/bf2f3b385cdfd8be9c670a2b1e7a7de8b1dd306d9f2acc3ffa0874fc2f5127b9/68747470733a2f2f6769746875622e6769746875626173736574732e636f6d2f696d616765732f69636f6e732f656d6f6a692f756e69636f64652f323731342e706e67" data-canonical-src="https://github.githubassets.com/images/icons/emoji/unicode/2714.png" width="20" height="20" align="absmiddle"></td>
<td align="center"><img class="emoji" title=":heavy_multiplication_x:" alt=":heavy_multiplication_x:" src="https://camo.githubusercontent.com/21ebe3b72bd8dfe217539b455e92121f906a4365c42e41b72ba2724d15e7a80e/68747470733a2f2f6769746875622e6769746875626173736574732e636f6d2f696d616765732f69636f6e732f656d6f6a692f756e69636f64652f323731362e706e67" data-canonical-src="https://github.githubassets.com/images/icons/emoji/unicode/2716.png" width="20" height="20" align="absmiddle"></td>
<td align="center"><img class="emoji" title=":heavy_multiplication_x:" alt=":heavy_multiplication_x:" src="https://camo.githubusercontent.com/21ebe3b72bd8dfe217539b455e92121f906a4365c42e41b72ba2724d15e7a80e/68747470733a2f2f6769746875622e6769746875626173736574732e636f6d2f696d616765732f69636f6e732f656d6f6a692f756e69636f64652f323731362e706e67" data-canonical-src="https://github.githubassets.com/images/icons/emoji/unicode/2716.png" width="20" height="20" align="absmiddle"></td>
</tr>
<tr>
<td>
<a href="https://wiki.fhem.de/wiki/HM-CFG-LAN_LAN_Konfigurations-Adapter" rel="nofollow">HM-CFG-LAN </a><br><sub>(obsolete) </sub>
</td>
<td>LAN Radio Module </td>
<td align="center"><img class="emoji" title=":heavy_check_mark:" alt=":heavy_check_mark:" src="https://camo.githubusercontent.com/bf2f3b385cdfd8be9c670a2b1e7a7de8b1dd306d9f2acc3ffa0874fc2f5127b9/68747470733a2f2f6769746875622e6769746875626173736574732e636f6d2f696d616765732f69636f6e732f656d6f6a692f756e69636f64652f323731342e706e67" data-canonical-src="https://github.githubassets.com/images/icons/emoji/unicode/2714.png" width="20" height="20" align="absmiddle"></td>
<td align="center"><img class="emoji" title=":heavy_multiplication_x:" alt=":heavy_multiplication_x:" src="https://camo.githubusercontent.com/21ebe3b72bd8dfe217539b455e92121f906a4365c42e41b72ba2724d15e7a80e/68747470733a2f2f6769746875622e6769746875626173736574732e636f6d2f696d616765732f69636f6e732f656d6f6a692f756e69636f64652f323731362e706e67" data-canonical-src="https://github.githubassets.com/images/icons/emoji/unicode/2716.png" width="20" height="20" align="absmiddle"></td>
<td align="center"><img class="emoji" title=":heavy_multiplication_x:" alt=":heavy_multiplication_x:" src="https://camo.githubusercontent.com/21ebe3b72bd8dfe217539b455e92121f906a4365c42e41b72ba2724d15e7a80e/68747470733a2f2f6769746875622e6769746875626173736574732e636f6d2f696d616765732f69636f6e732f656d6f6a692f756e69636f64652f323731362e706e67" data-canonical-src="https://github.githubassets.com/images/icons/emoji/unicode/2716.png" width="20" height="20" align="absmiddle"></td>
<td align="center"><img class="emoji" title=":heavy_multiplication_x:" alt=":heavy_multiplication_x:" src="https://camo.githubusercontent.com/21ebe3b72bd8dfe217539b455e92121f906a4365c42e41b72ba2724d15e7a80e/68747470733a2f2f6769746875622e6769746875626173736574732e636f6d2f696d616765732f69636f6e732f656d6f6a692f756e69636f64652f323731362e706e67" data-canonical-src="https://github.githubassets.com/images/icons/emoji/unicode/2716.png" width="20" height="20" align="absmiddle"></td>
</tr>
<tr>
<td>
<a href="https://wiki.fhem.de/wiki/HM-CFG-USB_USB_Konfigurations-Adapter" rel="nofollow">HM-CFG-USB-2 </a><br><sub>(obsolete) </sub>
</td>
<td>USB Radio Module Stick </td>
<td align="center"><img class="emoji" title=":heavy_check_mark:" alt=":heavy_check_mark:" src="https://camo.githubusercontent.com/bf2f3b385cdfd8be9c670a2b1e7a7de8b1dd306d9f2acc3ffa0874fc2f5127b9/68747470733a2f2f6769746875622e6769746875626173736574732e636f6d2f696d616765732f69636f6e732f656d6f6a692f756e69636f64652f323731342e706e67" data-canonical-src="https://github.githubassets.com/images/icons/emoji/unicode/2714.png" width="20" height="20" align="absmiddle"></td>
<td align="center"><img class="emoji" title=":heavy_multiplication_x:" alt=":heavy_multiplication_x:" src="https://camo.githubusercontent.com/21ebe3b72bd8dfe217539b455e92121f906a4365c42e41b72ba2724d15e7a80e/68747470733a2f2f6769746875622e6769746875626173736574732e636f6d2f696d616765732f69636f6e732f656d6f6a692f756e69636f64652f323731362e706e67" data-canonical-src="https://github.githubassets.com/images/icons/emoji/unicode/2716.png" width="20" height="20" align="absmiddle"></td>
<td align="center"><img class="emoji" title=":heavy_multiplication_x:" alt=":heavy_multiplication_x:" src="https://camo.githubusercontent.com/21ebe3b72bd8dfe217539b455e92121f906a4365c42e41b72ba2724d15e7a80e/68747470733a2f2f6769746875622e6769746875626173736574732e636f6d2f696d616765732f69636f6e732f656d6f6a692f756e69636f64652f323731362e706e67" data-canonical-src="https://github.githubassets.com/images/icons/emoji/unicode/2716.png" width="20" height="20" align="absmiddle"></td>
<td align="center"><img class="emoji" title=":heavy_multiplication_x:" alt=":heavy_multiplication_x:" src="https://camo.githubusercontent.com/21ebe3b72bd8dfe217539b455e92121f906a4365c42e41b72ba2724d15e7a80e/68747470733a2f2f6769746875622e6769746875626173736574732e636f6d2f696d616765732f69636f6e732f656d6f6a692f756e69636f64652f323731362e706e67" data-canonical-src="https://github.githubassets.com/images/icons/emoji/unicode/2716.png" width="20" height="20" align="absmiddle"></td>
</tr>
<tr>
<td>
<a href="https://www.piotek.de/PB-HULIP" rel="nofollow">PB- </a>/ <a href="https://shop.busware.de/product_info.php/products_id/128" rel="nofollow">HULIP TRXC2-USB </a><br><sub>(unsupported!  <a href="https://homematic-forum.de/forum/viewtopic.php?f=65&amp;t=68238" rel="nofollow">see here </a>) </sub>
</td>
<td>USB Radio Module Stick </td>
<td align="center"><img class="emoji" title=":heavy_multiplication_x:" alt=":heavy_multiplication_x:" src="https://camo.githubusercontent.com/21ebe3b72bd8dfe217539b455e92121f906a4365c42e41b72ba2724d15e7a80e/68747470733a2f2f6769746875622e6769746875626173736574732e636f6d2f696d616765732f69636f6e732f656d6f6a692f756e69636f64652f323731362e706e67" data-canonical-src="https://github.githubassets.com/images/icons/emoji/unicode/2716.png" width="20" height="20" align="absmiddle"></td>
<td align="center"><img class="emoji" title=":heavy_multiplication_x:" alt=":heavy_multiplication_x:" src="https://camo.githubusercontent.com/21ebe3b72bd8dfe217539b455e92121f906a4365c42e41b72ba2724d15e7a80e/68747470733a2f2f6769746875622e6769746875626173736574732e636f6d2f696d616765732f69636f6e732f656d6f6a692f756e69636f64652f323731362e706e67" data-canonical-src="https://github.githubassets.com/images/icons/emoji/unicode/2716.png" width="20" height="20" align="absmiddle"></td>
<td align="center"><img class="emoji" title=":heavy_multiplication_x:" alt=":heavy_multiplication_x:" src="https://camo.githubusercontent.com/21ebe3b72bd8dfe217539b455e92121f906a4365c42e41b72ba2724d15e7a80e/68747470733a2f2f6769746875622e6769746875626173736574732e636f6d2f696d616765732f69636f6e732f656d6f6a692f756e69636f64652f323731362e706e67" data-canonical-src="https://github.githubassets.com/images/icons/emoji/unicode/2716.png" width="20" height="20" align="absmiddle"></td>
<td align="center"><img class="emoji" title=":heavy_multiplication_x:" alt=":heavy_multiplication_x:" src="https://camo.githubusercontent.com/21ebe3b72bd8dfe217539b455e92121f906a4365c42e41b72ba2724d15e7a80e/68747470733a2f2f6769746875622e6769746875626173736574732e636f6d2f696d616765732f69636f6e732f656d6f6a692f756e69636f64652f323731362e706e67" data-canonical-src="https://github.githubassets.com/images/icons/emoji/unicode/2716.png" width="20" height="20" align="absmiddle"></td>
</tr>
<tr>
<td>
<a href="https://www.piotek.de/PB-HUL" rel="nofollow">PB-HUL </a>/ <a href="https://shop.busware.de/product_info.php/products_id/129" rel="nofollow">HB-OCCU-USB </a><br><sub>(unsupported!  <a href="https://homematic-forum.de/forum/viewtopic.php?f=65&amp;t=68238" rel="nofollow">see here </a>) </sub>
</td>
<td>USB Radio Module Stick </td>
<td align="center"><img class="emoji" title=":heavy_multiplication_x:" alt=":heavy_multiplication_x:" src="https://camo.githubusercontent.com/21ebe3b72bd8dfe217539b455e92121f906a4365c42e41b72ba2724d15e7a80e/68747470733a2f2f6769746875622e6769746875626173736574732e636f6d2f696d616765732f69636f6e732f656d6f6a692f756e69636f64652f323731362e706e67" data-canonical-src="https://github.githubassets.com/images/icons/emoji/unicode/2716.png" width="20" height="20" align="absmiddle"></td>
<td align="center"><img class="emoji" title=":heavy_multiplication_x:" alt=":heavy_multiplication_x:" src="https://camo.githubusercontent.com/21ebe3b72bd8dfe217539b455e92121f906a4365c42e41b72ba2724d15e7a80e/68747470733a2f2f6769746875622e6769746875626173736574732e636f6d2f696d616765732f69636f6e732f656d6f6a692f756e69636f64652f323731362e706e67" data-canonical-src="https://github.githubassets.com/images/icons/emoji/unicode/2716.png" width="20" height="20" align="absmiddle"></td>
<td align="center"><img class="emoji" title=":heavy_multiplication_x:" alt=":heavy_multiplication_x:" src="https://camo.githubusercontent.com/21ebe3b72bd8dfe217539b455e92121f906a4365c42e41b72ba2724d15e7a80e/68747470733a2f2f6769746875622e6769746875626173736574732e636f6d2f696d616765732f69636f6e732f656d6f6a692f756e69636f64652f323731362e706e67" data-canonical-src="https://github.githubassets.com/images/icons/emoji/unicode/2716.png" width="20" height="20" align="absmiddle"></td>
<td align="center"><img class="emoji" title=":heavy_multiplication_x:" alt=":heavy_multiplication_x:" src="https://camo.githubusercontent.com/21ebe3b72bd8dfe217539b455e92121f906a4365c42e41b72ba2724d15e7a80e/68747470733a2f2f6769746875622e6769746875626173736574732e636f6d2f696d616765732f69636f6e732f656d6f6a692f756e69636f64652f323731362e706e67" data-canonical-src="https://github.githubassets.com/images/icons/emoji/unicode/2716.png" width="20" height="20" align="absmiddle"></td>
</tr>
</tbody>
</table>
<p><strong>USB / LAN adapter boards (for RPI-RF-MOD / HM-MOD-RPI-PCB): </strong></p>
<table role="table">
<thead>
<tr>
<th></th>
<th></th>
<th align="center">HomeMatic <br>Funk </th>
<th align="center">homematicIP <br>Funk </th>
<th align="center">HomeMatic <br>Wired </th>
<th align="center">homematicIP <br>Wired </th>
</tr>
</thead>
<tbody>
<tr>
<td>
<a href="https://smartkram.de/produkt/platine-hb-rf-usb-tk/" rel="nofollow">HB-RF-USB </a><br><sub>( <a href="https://homematic-forum.de/forum/viewtopic.php?f=69&amp;t=47691#p477528" rel="nofollow">Discussion </a>) </sub>
</td>
<td>USB Radio Module Adapter </td>
<td align="center"><img class="emoji" title=":heavy_check_mark:" alt=":heavy_check_mark:" src="https://camo.githubusercontent.com/bf2f3b385cdfd8be9c670a2b1e7a7de8b1dd306d9f2acc3ffa0874fc2f5127b9/68747470733a2f2f6769746875622e6769746875626173736574732e636f6d2f696d616765732f69636f6e732f656d6f6a692f756e69636f64652f323731342e706e67" data-canonical-src="https://github.githubassets.com/images/icons/emoji/unicode/2714.png" width="20" height="20" align="absmiddle"></td>
<td align="center"><img class="emoji" title=":heavy_check_mark:" alt=":heavy_check_mark:" src="https://camo.githubusercontent.com/bf2f3b385cdfd8be9c670a2b1e7a7de8b1dd306d9f2acc3ffa0874fc2f5127b9/68747470733a2f2f6769746875622e6769746875626173736574732e636f6d2f696d616765732f69636f6e732f656d6f6a692f756e69636f64652f323731342e706e67" data-canonical-src="https://github.githubassets.com/images/icons/emoji/unicode/2714.png" width="20" height="20" align="absmiddle"></td>
<td align="center">
<img class="emoji" title=":heavy_check_mark:" alt=":heavy_check_mark:" src="https://camo.githubusercontent.com/bf2f3b385cdfd8be9c670a2b1e7a7de8b1dd306d9f2acc3ffa0874fc2f5127b9/68747470733a2f2f6769746875622e6769746875626173736574732e636f6d2f696d616765732f69636f6e732f656d6f6a692f756e69636f64652f323731342e706e67" data-canonical-src="https://github.githubassets.com/images/icons/emoji/unicode/2714.png" width="20" height="20" align="absmiddle"><br><sub>+ HMW-LGW </sub>
</td>
<td align="center">
<img class="emoji" title=":heavy_check_mark:" alt=":heavy_check_mark:" src="https://camo.githubusercontent.com/bf2f3b385cdfd8be9c670a2b1e7a7de8b1dd306d9f2acc3ffa0874fc2f5127b9/68747470733a2f2f6769746875622e6769746875626173736574732e636f6d2f696d616765732f69636f6e732f656d6f6a692f756e69636f64652f323731342e706e67" data-canonical-src="https://github.githubassets.com/images/icons/emoji/unicode/2714.png" width="20" height="20" align="absmiddle"><br><sub>+ RPI-RF-MOD <br>+ HmIPW-DRAP </sub>
</td>
</tr>
<tr>
<td>
<a href="https://smartkram.de/produkt/platine-hb-rf-usb-2/" rel="nofollow">HB-RF-USB-2 </a><br><sub>( <a href="https://homematic-forum.de/forum/viewtopic.php?f=76&amp;t=58988#p583815" rel="nofollow">Discussion </a>) </sub>
</td>
<td>USB Radio Module Adapter </td>
<td align="center"><img class="emoji" title=":heavy_check_mark:" alt=":heavy_check_mark:" src="https://camo.githubusercontent.com/bf2f3b385cdfd8be9c670a2b1e7a7de8b1dd306d9f2acc3ffa0874fc2f5127b9/68747470733a2f2f6769746875622e6769746875626173736574732e636f6d2f696d616765732f69636f6e732f656d6f6a692f756e69636f64652f323731342e706e67" data-canonical-src="https://github.githubassets.com/images/icons/emoji/unicode/2714.png" width="20" height="20" align="absmiddle"></td>
<td align="center"><img class="emoji" title=":heavy_check_mark:" alt=":heavy_check_mark:" src="https://camo.githubusercontent.com/bf2f3b385cdfd8be9c670a2b1e7a7de8b1dd306d9f2acc3ffa0874fc2f5127b9/68747470733a2f2f6769746875622e6769746875626173736574732e636f6d2f696d616765732f69636f6e732f656d6f6a692f756e69636f64652f323731342e706e67" data-canonical-src="https://github.githubassets.com/images/icons/emoji/unicode/2714.png" width="20" height="20" align="absmiddle"></td>
<td align="center">
<img class="emoji" title=":heavy_check_mark:" alt=":heavy_check_mark:" src="https://camo.githubusercontent.com/bf2f3b385cdfd8be9c670a2b1e7a7de8b1dd306d9f2acc3ffa0874fc2f5127b9/68747470733a2f2f6769746875622e6769746875626173736574732e636f6d2f696d616765732f69636f6e732f656d6f6a692f756e69636f64652f323731342e706e67" data-canonical-src="https://github.githubassets.com/images/icons/emoji/unicode/2714.png" width="20" height="20" align="absmiddle"><br><sub>+ HMW-LGW </sub>
</td>
<td align="center">
<img class="emoji" title=":heavy_check_mark:" alt=":heavy_check_mark:" src="https://camo.githubusercontent.com/bf2f3b385cdfd8be9c670a2b1e7a7de8b1dd306d9f2acc3ffa0874fc2f5127b9/68747470733a2f2f6769746875622e6769746875626173736574732e636f6d2f696d616765732f69636f6e732f656d6f6a692f756e69636f64652f323731342e706e67" data-canonical-src="https://github.githubassets.com/images/icons/emoji/unicode/2714.png" width="20" height="20" align="absmiddle"><br><sub>+ RPI-RF-MOD <br>+ HmIPW-DRAP </sub>
</td>
</tr>
<tr>
<td>
<a href="https://smartkram.de/produkt/platine-hb-rf-eth/" rel="nofollow">HB-RF-ETH </a><br><sub>mind. 3.55.10+ ( <a href="https://homematic-forum.de/forum/viewtopic.php?f=76&amp;t=60150" rel="nofollow">Discussion </a>) </sub>
</td>
<td>LAN Radio Module Adapter </td>
<td align="center"><img class="emoji" title=":heavy_check_mark:" alt=":heavy_check_mark:" src="https://camo.githubusercontent.com/bf2f3b385cdfd8be9c670a2b1e7a7de8b1dd306d9f2acc3ffa0874fc2f5127b9/68747470733a2f2f6769746875622e6769746875626173736574732e636f6d2f696d616765732f69636f6e732f656d6f6a692f756e69636f64652f323731342e706e67" data-canonical-src="https://github.githubassets.com/images/icons/emoji/unicode/2714.png" width="20" height="20" align="absmiddle"></td>
<td align="center"><img class="emoji" title=":heavy_check_mark:" alt=":heavy_check_mark:" src="https://camo.githubusercontent.com/bf2f3b385cdfd8be9c670a2b1e7a7de8b1dd306d9f2acc3ffa0874fc2f5127b9/68747470733a2f2f6769746875622e6769746875626173736574732e636f6d2f696d616765732f69636f6e732f656d6f6a692f756e69636f64652f323731342e706e67" data-canonical-src="https://github.githubassets.com/images/icons/emoji/unicode/2714.png" width="20" height="20" align="absmiddle"></td>
<td align="center">
<img class="emoji" title=":heavy_check_mark:" alt=":heavy_check_mark:" src="https://camo.githubusercontent.com/bf2f3b385cdfd8be9c670a2b1e7a7de8b1dd306d9f2acc3ffa0874fc2f5127b9/68747470733a2f2f6769746875622e6769746875626173736574732e636f6d2f696d616765732f69636f6e732f656d6f6a692f756e69636f64652f323731342e706e67" data-canonical-src="https://github.githubassets.com/images/icons/emoji/unicode/2714.png" width="20" height="20" align="absmiddle"><br><sub>+ HMW-LGW </sub>
</td>
<td align="center">
<img class="emoji" title=":heavy_check_mark:" alt=":heavy_check_mark:" src="https://camo.githubusercontent.com/bf2f3b385cdfd8be9c670a2b1e7a7de8b1dd306d9f2acc3ffa0874fc2f5127b9/68747470733a2f2f6769746875622e6769746875626173736574732e636f6d2f696d616765732f69636f6e732f656d6f6a692f756e69636f64652f323731342e706e67" data-canonical-src="https://github.githubassets.com/images/icons/emoji/unicode/2714.png" width="20" height="20" align="absmiddle"><br><sub>+ RPI-RF-MOD <br>+ HmIPW-DRAP </sub>
</td>
</tr>
</tbody>
</table>
<p><strong>Wired/RS485 LAN/Access-Gateway: </strong></p>
<table role="table">
<thead>
<tr>
<th></th>
<th></th>
<th align="center">HomeMatic <br>Funk </th>
<th align="center">homematicIP <br>Funk </th>
<th align="center">HomeMatic <br>Wired </th>
<th align="center">homematicIP <br>Wired </th>
</tr>
</thead>
<tbody>
<tr>
<td><a href="https://de.elv.com/homematic-ip-wired-access-point-drap-vde-zertifiziert-152465" rel="nofollow">HmIPW-DRAP </a></td>
<td>LAN Wired Access Point </td>
<td align="center"><img class="emoji" title=":heavy_multiplication_x:" alt=":heavy_multiplication_x:" src="https://camo.githubusercontent.com/21ebe3b72bd8dfe217539b455e92121f906a4365c42e41b72ba2724d15e7a80e/68747470733a2f2f6769746875622e6769746875626173736574732e636f6d2f696d616765732f69636f6e732f656d6f6a692f756e69636f64652f323731362e706e67" data-canonical-src="https://github.githubassets.com/images/icons/emoji/unicode/2716.png" width="20" height="20" align="absmiddle"></td>
<td align="center"><img class="emoji" title=":heavy_multiplication_x:" alt=":heavy_multiplication_x:" src="https://camo.githubusercontent.com/21ebe3b72bd8dfe217539b455e92121f906a4365c42e41b72ba2724d15e7a80e/68747470733a2f2f6769746875622e6769746875626173736574732e636f6d2f696d616765732f69636f6e732f656d6f6a692f756e69636f64652f323731362e706e67" data-canonical-src="https://github.githubassets.com/images/icons/emoji/unicode/2716.png" width="20" height="20" align="absmiddle"></td>
<td align="center"><img class="emoji" title=":heavy_multiplication_x:" alt=":heavy_multiplication_x:" src="https://camo.githubusercontent.com/21ebe3b72bd8dfe217539b455e92121f906a4365c42e41b72ba2724d15e7a80e/68747470733a2f2f6769746875622e6769746875626173736574732e636f6d2f696d616765732f69636f6e732f656d6f6a692f756e69636f64652f323731362e706e67" data-canonical-src="https://github.githubassets.com/images/icons/emoji/unicode/2716.png" width="20" height="20" align="absmiddle"></td>
<td align="center">
<img class="emoji" title=":heavy_check_mark:" alt=":heavy_check_mark:" src="https://camo.githubusercontent.com/bf2f3b385cdfd8be9c670a2b1e7a7de8b1dd306d9f2acc3ffa0874fc2f5127b9/68747470733a2f2f6769746875622e6769746875626173736574732e636f6d2f696d616765732f69636f6e732f656d6f6a692f756e69636f64652f323731342e706e67" data-canonical-src="https://github.githubassets.com/images/icons/emoji/unicode/2714.png" width="20" height="20" align="absmiddle"><br><sub>+ RPI-RF-MOD </sub>
</td>
</tr>
<tr>
<td><a href="https://de.elv.com/homematic-wired-rs485-lan-gateway-hutschienenmontage-hmw-lgw-o-dr-gs-eu-fuer-smart-home-hausautomation-103755" rel="nofollow">HMW-LGW-O-DR-GS-EU </a></td>
<td>LAN Wired-Gateway </td>
<td align="center"><img class="emoji" title=":heavy_multiplication_x:" alt=":heavy_multiplication_x:" src="https://camo.githubusercontent.com/21ebe3b72bd8dfe217539b455e92121f906a4365c42e41b72ba2724d15e7a80e/68747470733a2f2f6769746875622e6769746875626173736574732e636f6d2f696d616765732f69636f6e732f656d6f6a692f756e69636f64652f323731362e706e67" data-canonical-src="https://github.githubassets.com/images/icons/emoji/unicode/2716.png" width="20" height="20" align="absmiddle"></td>
<td align="center"><img class="emoji" title=":heavy_multiplication_x:" alt=":heavy_multiplication_x:" src="https://camo.githubusercontent.com/21ebe3b72bd8dfe217539b455e92121f906a4365c42e41b72ba2724d15e7a80e/68747470733a2f2f6769746875622e6769746875626173736574732e636f6d2f696d616765732f69636f6e732f656d6f6a692f756e69636f64652f323731362e706e67" data-canonical-src="https://github.githubassets.com/images/icons/emoji/unicode/2716.png" width="20" height="20" align="absmiddle"></td>
<td align="center"><img class="emoji" title=":heavy_check_mark:" alt=":heavy_check_mark:" src="https://camo.githubusercontent.com/bf2f3b385cdfd8be9c670a2b1e7a7de8b1dd306d9f2acc3ffa0874fc2f5127b9/68747470733a2f2f6769746875622e6769746875626173736574732e636f6d2f696d616765732f69636f6e732f656d6f6a692f756e69636f64652f323731342e706e67" data-canonical-src="https://github.githubassets.com/images/icons/emoji/unicode/2714.png" width="20" height="20" align="absmiddle"></td>
<td align="center"><img class="emoji" title=":heavy_multiplication_x:" alt=":heavy_multiplication_x:" src="https://camo.githubusercontent.com/21ebe3b72bd8dfe217539b455e92121f906a4365c42e41b72ba2724d15e7a80e/68747470733a2f2f6769746875622e6769746875626173736574732e636f6d2f696d616765732f69636f6e732f656d6f6a692f756e69636f64652f323731362e706e67" data-canonical-src="https://github.githubassets.com/images/icons/emoji/unicode/2716.png" width="20" height="20" align="absmiddle"></td>
</tr>
</tbody>
</table>
<p><strong>RF-/Funk LAN/Access-Gateway (Repeater): </strong></p>
<table role="table">
<thead>
<tr>
<th></th>
<th></th>
<th align="center">HomeMatic <br>Funk </th>
<th align="center">homematicIP <br>Funk </th>
<th align="center">HomeMatic <br>Wired </th>
<th align="center">homematicIP <br>Wired </th>
</tr>
</thead>
<tbody>
<tr>
<td>
<a href="https://de.elv.com/homematic-ip-access-point-hmip-hap-fuer-smart-home-hausautomation-140887" rel="nofollow">HmIP-HAP </a><br><sub>mind. 3.53.30+ </sub>
</td>
<td>LAN HmIP Access Point </td>
<td align="center"><img class="emoji" title=":heavy_multiplication_x:" alt=":heavy_multiplication_x:" src="https://camo.githubusercontent.com/21ebe3b72bd8dfe217539b455e92121f906a4365c42e41b72ba2724d15e7a80e/68747470733a2f2f6769746875622e6769746875626173736574732e636f6d2f696d616765732f69636f6e732f656d6f6a692f756e69636f64652f323731362e706e67" data-canonical-src="https://github.githubassets.com/images/icons/emoji/unicode/2716.png" width="20" height="20" align="absmiddle"></td>
<td align="center">
<img class="emoji" title=":heavy_check_mark:" alt=":heavy_check_mark:" src="https://camo.githubusercontent.com/bf2f3b385cdfd8be9c670a2b1e7a7de8b1dd306d9f2acc3ffa0874fc2f5127b9/68747470733a2f2f6769746875622e6769746875626173736574732e636f6d2f696d616765732f69636f6e732f656d6f6a692f756e69636f64652f323731342e706e67" data-canonical-src="https://github.githubassets.com/images/icons/emoji/unicode/2714.png" width="20" height="20" align="absmiddle"><br><sub>+ RPI-RF-MOD </sub>
</td>
<td align="center"><img class="emoji" title=":heavy_multiplication_x:" alt=":heavy_multiplication_x:" src="https://camo.githubusercontent.com/21ebe3b72bd8dfe217539b455e92121f906a4365c42e41b72ba2724d15e7a80e/68747470733a2f2f6769746875622e6769746875626173736574732e636f6d2f696d616765732f69636f6e732f656d6f6a692f756e69636f64652f323731362e706e67" data-canonical-src="https://github.githubassets.com/images/icons/emoji/unicode/2716.png" width="20" height="20" align="absmiddle"></td>
<td align="center"><img class="emoji" title=":heavy_multiplication_x:" alt=":heavy_multiplication_x:" src="https://camo.githubusercontent.com/21ebe3b72bd8dfe217539b455e92121f906a4365c42e41b72ba2724d15e7a80e/68747470733a2f2f6769746875622e6769746875626173736574732e636f6d2f696d616765732f69636f6e732f656d6f6a692f756e69636f64652f323731362e706e67" data-canonical-src="https://github.githubassets.com/images/icons/emoji/unicode/2716.png" width="20" height="20" align="absmiddle"></td>
</tr>
<tr>
<td><a href="https://de.elv.com/homematic-funk-lan-gateway-hm-lgw-o-tw-w-eu-fuer-smart-home-hausautomation-104029" rel="nofollow">HM-LGW-O-TW-W-EU </a></td>
<td>LAN RF-Gateway </td>
<td align="center"><img class="emoji" title=":heavy_check_mark:" alt=":heavy_check_mark:" src="https://camo.githubusercontent.com/bf2f3b385cdfd8be9c670a2b1e7a7de8b1dd306d9f2acc3ffa0874fc2f5127b9/68747470733a2f2f6769746875622e6769746875626173736574732e636f6d2f696d616765732f69636f6e732f656d6f6a692f756e69636f64652f323731342e706e67" data-canonical-src="https://github.githubassets.com/images/icons/emoji/unicode/2714.png" width="20" height="20" align="absmiddle"></td>
<td align="center"><img class="emoji" title=":heavy_multiplication_x:" alt=":heavy_multiplication_x:" src="https://camo.githubusercontent.com/21ebe3b72bd8dfe217539b455e92121f906a4365c42e41b72ba2724d15e7a80e/68747470733a2f2f6769746875622e6769746875626173736574732e636f6d2f696d616765732f69636f6e732f656d6f6a692f756e69636f64652f323731362e706e67" data-canonical-src="https://github.githubassets.com/images/icons/emoji/unicode/2716.png" width="20" height="20" align="absmiddle"></td>
<td align="center"><img class="emoji" title=":heavy_multiplication_x:" alt=":heavy_multiplication_x:" src="https://camo.githubusercontent.com/21ebe3b72bd8dfe217539b455e92121f906a4365c42e41b72ba2724d15e7a80e/68747470733a2f2f6769746875622e6769746875626173736574732e636f6d2f696d616765732f69636f6e732f656d6f6a692f756e69636f64652f323731362e706e67" data-canonical-src="https://github.githubassets.com/images/icons/emoji/unicode/2716.png" width="20" height="20" align="absmiddle"></td>
<td align="center"><img class="emoji" title=":heavy_multiplication_x:" alt=":heavy_multiplication_x:" src="https://camo.githubusercontent.com/21ebe3b72bd8dfe217539b455e92121f906a4365c42e41b72ba2724d15e7a80e/68747470733a2f2f6769746875622e6769746875626173736574732e636f6d2f696d616765732f69636f6e732f656d6f6a692f756e69636f64652f323731362e706e67" data-canonical-src="https://github.githubassets.com/images/icons/emoji/unicode/2716.png" width="20" height="20" align="absmiddle"></td>
</tr>
</tbody>
</table>
</li>
</ol>
<h2>
<a id="user-content-features" class="anchor" href="#features" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M7.775 3.275a.75.75 0 001.06 1.06l1.25-1.25a2 2 0 112.83 2.83l-2.5 2.5a2 2 0 01-2.83 0 .75.75 0 00-1.06 1.06 3.5 3.5 0 004.95 0l2.5-2.5a3.5 3.5 0 00-4.95-4.95l-1.25 1.25zm-4.69 9.64a2 2 0 010-2.83l2.5-2.5a2 2 0 012.83 0 .75.75 0 001.06-1.06 3.5 3.5 0 00-4.95 0l-2.5 2.5a3.5 3.5 0 004.95 4.95l1.25-1.25a.75.75 0 00-1.06-1.06l-1.25 1.25a2 2 0 01-2.83 0z"></path></svg></a>Features </h2>
<p>Due to the system, RaspberryMatic is 100% compatible with the operating system software of a CCU control center from the company eQ3 / ELV (CCU2 / CCU3) (which has the same version status).  This means that not only the same HomeMatic / homematicIP devices can be taught in / used, RaspberryMatic is also completely compatible in terms of functionality and WebUI.  Furthermore, the complete configuration can be exchanged between the standard operating system software of eQ3 / ELV and RaspberryMatic and a change between the two operating systems is possible at any time. </p>
<p>In addition, RaspberryMatic brings a whole range of improvements / extensions, new features and partially already integrated bug fixes, which either <em>have </em>not yet been adopted in the original CCU firmware by the company eQ3 / ELV or should not be adopted from a commercial point of view. </p>
<p>An excerpt of these partially exclusive features that RaspberryMatic brings with it compared to a CCU2 / CCU3 control center can be viewed here: </p>
<h4>
<a id="user-content-verbesserte-hardwareintegration" class="anchor" href="#verbesserte-hardwareintegration" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M7.775 3.275a.75.75 0 001.06 1.06l1.25-1.25a2 2 0 112.83 2.83l-2.5 2.5a2 2 0 01-2.83 0 .75.75 0 00-1.06 1.06 3.5 3.5 0 004.95 0l2.5-2.5a3.5 3.5 0 00-4.95-4.95l-1.25 1.25zm-4.69 9.64a2 2 0 010-2.83l2.5-2.5a2 2 0 012.83 0 .75.75 0 001.06-1.06 3.5 3.5 0 00-4.95 0l-2.5 2.5a3.5 3.5 0 004.95 4.95l1.25-1.25a.75.75 0 00-1.06-1.06l-1.25 1.25a2 2 0 01-2.83 0z"></path></svg></a>Improved hardware integration </h4>
<ul>
<li>Runs on <strong>all </strong>RaspberryPi and ASUS Tinkerboard single-board computer models </li>
<li>Can be operated as a virtualized x86 variant under virtualization environments such as vmWare ESXi, Proxmox, VirtualBox, Synology VMM, etc. </li>
<li>Use of the onboard LEDs to display the health status of the running system, so that the green LED flashes in the normal state in the rhythm of the system load and the red LED either flashes regularly when booting or signals an error. </li>
<li>In contrast to the standard CCU, RaspberryMatic can be used to combine several connected radio modules into one system.  For example, a <code>HmIP-RFUSB</code>together with one <code>HM-CFG-USB-2</code>operated to control homematicIP and HomeMatic / BidCos-RF devices and thus also to ensure optimized duty cycle behavior. </li>
<li>A RaspberryMatic control center can also be used in combination with a <code>HM-MOD-RPI-PCB</code>Radio module to a pure LAN gateway ( <code>HM-LGW-O-TW-W-EU</code>) so that it can be used as an additional LAN gateway for HomeMatic / BidCos-RF communication with a main CCU system. </li>
<li>Support to operate RaspberryMatic completely without GPIO / USB radio module and to use it as a pure LAN-based main CCU and thus with BidCos-RF LAN gateways ( <code>HM-LGW-O-TW-W-EU</code>) to operate in a network. </li>
<li>Support to operate the system via external USB connected devices (USB stick, USB SSD, etc.) or to install it on any internal eMMC memory (e.g. ASUS Tinkerboard S). </li>
<li>Possible WLAN / WiFi connection using the onboard WiFi functionality of a RaspberryPi, ASUS Tinkerboard or via externally connected USB WiFi sticks. </li>
<li>Possible Bluetooth use of the onboard Bluetooth functionality of a RaspberryPi, ASUS Tinkerboard or via externally operated USB Bluetooth sticks. </li>
<li>Possibility of the so-called "USB Gadget" operation to connect a RaspberryPi Zero or RaspberryPi Zero W to another system (Linux / macOS / Windows) via USB cable and to use this as an Ethernet router. </li>
<li>Support for commissioning an uninterruptible power supply (UPS) via the following solutions:
 <ul>
<li>
<a href="http://networkupstools.org/" rel="nofollow">Network UPS Tools (NUT) </a>- To connect an external UPS via USB or network (e.g. Synology NAS) </li>
<li>GPIO-based UPS systems that are plugged directly onto the GPIO bus of a RaspberryPi / Tinkerboard:
 <ul>
<li><a href="http://www.s-usv.de/" rel="nofollow">S.USV </a></li>
<li><a href="https://www.reichelt.de/?ARTICLE=169883" rel="nofollow">PiUSV+ </a></li>
<li><a href="http://pimodules.com/" rel="nofollow">PiModules UPS PIco </a></li>
<li><a href="https://strompi.joy-it.net/strompi-2/" rel="nofollow">StromPi2 </a></li>
<li>
<a href="https://strompi.joy-it.net/strompi-3/" rel="nofollow">StromPi3 </a>(must be operated in the so-called 'Serialless' mode with the <a href="https://github.com/joy-it/strompi3">latest firmware </a>) </li>
</ul>
</li>
</ul>
</li>
<li>Support for the following so-called <em>Hardware Attached on Top (HAT) </em>boards that are plugged into the GPIO of a RaspberryPi / Tinkerboard and offer the following additional functionality:
 <ul>
<li>
<a href="http://de.farnell.com/element14/pi-desktop/element-14-pi-desktop-hatencl/dp/2687142" rel="nofollow">PiDesktop </a>- housing with HAT us separate power button and additional RTC clock (PCF8563) </li>
<li>
<a href="http://www.piface.org.uk/products/piface_clock/" rel="nofollow">PiFace Shim RTC </a>- RealTimeClock (RTC) HAT for RaspberryPi </li>
<li>
<a href="https://thepihut.com/products/mini-rtc-module-for-raspberry-pi" rel="nofollow">DS3231 </a>- RealTimeClock (RTC) HAT for RaspberryPi </li>
<li>
<a href="https://thepihut.com/products/ds1307-rtc-module-with-battery-for-raspberry-pi" rel="nofollow">DS1307 </a>- RealTimeClock (RTC) HAT for RaspberryPi </li>
</ul>
</li>
</ul>
<h4>
<a id="user-content-verbesserte-softwarekomponenten" class="anchor" href="#verbesserte-softwarekomponenten" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M7.775 3.275a.75.75 0 001.06 1.06l1.25-1.25a2 2 0 112.83 2.83l-2.5 2.5a2 2 0 01-2.83 0 .75.75 0 00-1.06 1.06 3.5 3.5 0 004.95 0l2.5-2.5a3.5 3.5 0 00-4.95-4.95l-1.25 1.25zm-4.69 9.64a2 2 0 010-2.83l2.5-2.5a2 2 0 012.83 0 .75.75 0 001.06-1.06 3.5 3.5 0 00-4.95 0l-2.5 2.5a3.5 3.5 0 004.95 4.95l1.25-1.25a.75.75 0 00-1.06-1.06l-1.25 1.25a2 2 0 01-2.83 0z"></path></svg></a>Improved software components </h4>
<ul>
<li>Integration of the latest community versions of the logic engine (ReGaHss) to provide the latest bug fixes and new features in the WebUI logic layer. </li>
<li>Additionally installed auxiliary programs for use e.g. via the command line:
 <ul>
<li>
<code>wiringPi</code>- GPIO library and tools to access the GPIO bus directly. </li>
<li>
<code>chrony</code>- Use of Chrony instead of ntpd as the main NTP daemon. </li>
<li>
<code>jq</code> - JSON Parsing Werkzeug </li>
<li>
<code>ethtool</code>- Command line tool to get additional information about the network connection </li>
<li>
<code>f2fs</code>- F2FS file system for optimized use of connected flash-based USB drives. </li>
<li>
<code>triggerAlarm.tcl</code>- Allows user-specific triggering of WebUI alarm messages </li>
<li>
<code>updateAddonContig.tcl</code>- Simplified tool for adding / removing additional buttons in the WebUI control panel </li>
</ul>
</li>
<li>Use of the latest Buildroot / Linux basic operating system version for optimized system security. </li>
<li>Use of the latest Linux LTS kernel for improved system integration. </li>
</ul>
<h4>
<a id="user-content-verbesserte-webui-funktionalitäten" class="anchor" href="#verbesserte-webui-funktionalit%C3%A4ten" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M7.775 3.275a.75.75 0 001.06 1.06l1.25-1.25a2 2 0 112.83 2.83l-2.5 2.5a2 2 0 01-2.83 0 .75.75 0 00-1.06 1.06 3.5 3.5 0 004.95 0l2.5-2.5a3.5 3.5 0 00-4.95-4.95l-1.25 1.25zm-4.69 9.64a2 2 0 010-2.83l2.5-2.5a2 2 0 012.83 0 .75.75 0 001.06-1.06 3.5 3.5 0 00-4.95 0l-2.5 2.5a3.5 3.5 0 004.95 4.95l1.25-1.25a.75.75 0 00-1.06-1.06l-1.25 1.25a2 2 0 01-2.83 0z"></path></svg></a>Improved WebUI functionalities </h4>
<p>Integration of more than 40 additional third-party modifications to the WebUI in order to receive the following additional features / improvements: </p>
<ul>
<li>Possibility to completely deactivate / hide the service messages for selected devices.  This allows unused devices to be put into a kind of "sleep mode" so that they do not continually generate service messages until they are used again. </li>
<li>Direct listing of important status messages (eg "config pending", "unreach", etc.) within the WebUI device list as well as direct display of the RSSI send / receive values ​​of the trained radio-based HomeMatic / homematicIP devices. </li>
<li>Additional representation of the battery level and valve opening degree in the WebUI representation of radiator valve actuators ( <code>HM-CC-RT-DN</code>,  <code>HMIP-eTRV</code>). </li>
<li>Completely redesigned, improved script editor based on "CodeMirror" which brings the following improvements over the rudimentary scripting editor of the standard software:
 <ul>
<li>Display of the line numbers </li>
<li>Syntax-Highlighting </li>
<li>Integrated, RegEx-based search &amp; replace function as well as display of matches via scroll bar </li>
<li>Integrated "command completion" to receive suggestions for function names when editing scripts </li>
<li>Bracket-based code folding for better structuring of scripts </li>
<li>Bracket highlighting to highlight the respective opening / closing bracket in a code block while editing </li>
<li>Automatic addition of closing brackets to avoid syntax errors </li>
<li>Activatable fullscreen mode to receive larger scripts within the WebUI in an improved view </li>
<li>Integration of additional keyboard shortcuts (e.g. <code>Ctrl-Q</code>: Automatic folding / unfolding) </li>
</ul>
</li>
<li>Possibility to carry out "equal" and "not equal" comparisons in conditions in WebUI programs. </li>
<li>Possibility to perform a forced boot process into the recovery system directly from the WebUI without having to press the button on the radio module. </li>
<li>Integration of improved routines for file upload / download of larger files from / to the WebUI. </li>
<li>CCU addon packages can be installed and used directly from the WebUI without a forced restart. </li>
<li>Additional display of the number of previously implemented security key changes (if this function has been activated). </li>
<li>Possibility of having all system variables added as user favorites sorted alphabetically in the WebUI. </li>
<li>Repaired browser cache handling so that after a firmware update it is no longer necessary to manually clear the browser cache. </li>
<li>Added "Apple Touch" icons functionality to get a corresponding icon when adding the WebUI as an iOS favorite on an iPad / iPhone. </li>
<li>Integration of various central bug fixes, which otherwise cause WebUI problems with spaces or special characters in different places. </li>
<li>System variables can now also be configured as user favorites despite a previous assignment of a variable to a device and displayed accordingly. </li>
<li>Various layout / view improvements for all table displays within the WebUI. </li>
<li>Improved or accelerated display of sorting and filtering in WebUI table views. </li>
<li>Improvements in the "DevConfig" extension so that the RSSI values ​​of homematicIP devices can now also be displayed correctly. </li>
</ul>
<h4>
<a id="user-content-verbesserte-ccu-funktionalität" class="anchor" href="#verbesserte-ccu-funktionalit%C3%A4t" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M7.775 3.275a.75.75 0 001.06 1.06l1.25-1.25a2 2 0 112.83 2.83l-2.5 2.5a2 2 0 01-2.83 0 .75.75 0 00-1.06 1.06 3.5 3.5 0 004.95 0l2.5-2.5a3.5 3.5 0 00-4.95-4.95l-1.25 1.25zm-4.69 9.64a2 2 0 010-2.83l2.5-2.5a2 2 0 012.83 0 .75.75 0 001.06-1.06 3.5 3.5 0 00-4.95 0l-2.5 2.5a3.5 3.5 0 004.95 4.95l1.25-1.25a.75.75 0 00-1.06-1.06l-1.25 1.25a2 2 0 01-2.83 0z"></path></svg></a>Improved CCU functionality </h4>
<ul>
<li>Automatically generate a <code>DutyCycle</code>System variables for the onboard radio module as well as every other LAN RF gateway for direct monitoring of the prescribed radio load as well as automatic WebUI alarms if the duty cycle value rises above 98% and thus a temporary suspension of radio communication is imminent. </li>
</ul>
<h4>
<a id="user-content-verbesserte-sicherheitsfunktionen" class="anchor" href="#verbesserte-sicherheitsfunktionen" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M7.775 3.275a.75.75 0 001.06 1.06l1.25-1.25a2 2 0 112.83 2.83l-2.5 2.5a2 2 0 01-2.83 0 .75.75 0 00-1.06 1.06 3.5 3.5 0 004.95 0l2.5-2.5a3.5 3.5 0 00-4.95-4.95l-1.25 1.25zm-4.69 9.64a2 2 0 010-2.83l2.5-2.5a2 2 0 012.83 0 .75.75 0 001.06-1.06 3.5 3.5 0 00-4.95 0l-2.5 2.5a3.5 3.5 0 004.95 4.95l1.25-1.25a.75.75 0 00-1.06-1.06l-1.25 1.25a2 2 0 01-2.83 0z"></path></svg></a>Improved security features </h4>
<ul>
<li>The necessary security certificates for the use of an encrypted HTTPS-based connection are generated directly within RaspberryMatic, instead of having these certificates generated in an insecure way via external servers. </li>
<li>Delivery of a corresponding <code>robots.txt</code>File to dissuade any web crawlers from integrating a system into the search if it was incorrectly made available via the Internet. </li>
<li>If the main memory is no longer available / free, the necessary HomeMatic services are now terminated prematurely as one of the last services, so that it should be ensured that the services of any memory-hungry add-ons should be terminated first so as not to endanger the general stability. </li>
<li>Carry out automatic nightly configuration backups as soon as a USB stick with sufficient storage space is connected. </li>
<li>Possibility to have the automatic nightly configuration backups carried out on other external devices (e.g. connected NAS / NFS drive). </li>
<li>Possibility of performing manual configuration backups using the SSH command line ( <code>createBackup.sh</code>,  <code>restoreBackup.sh</code>) </li>
</ul>
<h2>
<a id="user-content-limitationeneinschränkungen" class="anchor" href="#limitationeneinschr%C3%A4nkungen" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M7.775 3.275a.75.75 0 001.06 1.06l1.25-1.25a2 2 0 112.83 2.83l-2.5 2.5a2 2 0 01-2.83 0 .75.75 0 00-1.06 1.06 3.5 3.5 0 004.95 0l2.5-2.5a3.5 3.5 0 00-4.95-4.95l-1.25 1.25zm-4.69 9.64a2 2 0 010-2.83l2.5-2.5a2 2 0 012.83 0 .75.75 0 001.06-1.06 3.5 3.5 0 00-4.95 0l-2.5 2.5a3.5 3.5 0 004.95 4.95l1.25-1.25a.75.75 0 00-1.06-1.06l-1.25 1.25a2 2 0 01-2.83 0z"></path></svg></a>Limitations / restrictions </h2>
<ul>
<li>No web-based configuration / setup option for the WLAN / Bluetooth connection (WIP) </li>
<li>No web-based configuration / setup option for commissioning as a pure LAN gateway (WIP) </li>
<li>No web-based configuration / setup option for the configuration of the NUT-based UPS connection (WIP) </li>
</ul>
<h2>
<a id="user-content-lizenz--haftung" class="anchor" href="#lizenz--haftung" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M7.775 3.275a.75.75 0 001.06 1.06l1.25-1.25a2 2 0 112.83 2.83l-2.5 2.5a2 2 0 01-2.83 0 .75.75 0 00-1.06 1.06 3.5 3.5 0 004.95 0l2.5-2.5a3.5 3.5 0 00-4.95-4.95l-1.25 1.25zm-4.69 9.64a2 2 0 010-2.83l2.5-2.5a2 2 0 012.83 0 .75.75 0 001.06-1.06 3.5 3.5 0 00-4.95 0l-2.5 2.5a3.5 3.5 0 004.95 4.95l1.25-1.25a.75.75 0 00-1.06-1.06l-1.25 1.25a2 2 0 01-2.83 0z"></path></svg></a>License / liability </h2>
<p><em>RaspberryMatic </em>is being developed as a full-fledged open source project and is available under the Apache 2.0 license. Thus, RaspberryMatic can be obtained as free software by everyone free of charge and used indefinitely. However, parts of the software used in RaspberryMatic are themselves available under other OpenSource licenses (such as LPGPL, GPL, BSD, etc.) and are therefore also sold under the respective license conditions of these additionally delivered software. Furthermore, the HomeMatic-specific software components contained in RaspberryMatic, which come from the as part of the <a href="https://github.com/eq-3/occu">eQ3 OCCU </a>project project, are delivered under the terms of the <a href="https://github.com/eq-3/occu/blob/master/LicenseDE.txt">HomeMatic software license conditions </a>. </p>
<div class="snippet-clipboard-content position-relative"><pre><code>Copyright 2015-2020 Jens Maus &lt;mail@jens-maus.de&gt; and Contributors

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

    http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.
</code></pre><div class="zeroclipboard-container position-absolute right-0 top-0">
    <clipboard-copy aria-label="Copy" class="ClipboardButton btn js-clipboard-copy m-2 p-0 tooltipped-no-delay" data-copy-feedback="Copied!" data-tooltip-direction="w" value="Copyright 2015-2020 Jens Maus <mail@jens-maus.de> and Contributors

Licensed under the Apache License, Version 2.0 (the &quot;License&quot;);
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

    http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an &quot;AS IS&quot; BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.
" tabindex="0" role="button">
      <svg aria-hidden="true" viewBox="0 0 16 16" version="1.1" data-view-component="true" height="16" width="16" class="octicon octicon-clippy js-clipboard-clippy-icon m-2">
    <path fill-rule="evenodd" d="M5.75 1a.75.75 0 00-.75.75v3c0 .414.336.75.75.75h4.5a.75.75 0 00.75-.75v-3a.75.75 0 00-.75-.75h-4.5zm.75 3V2.5h3V4h-3zm-2.874-.467a.75.75 0 00-.752-1.298A1.75 1.75 0 002 3.75v9.5c0 .966.784 1.75 1.75 1.75h8.5A1.75 1.75 0 0014 13.25v-9.5a1.75 1.75 0 00-.874-1.515.75.75 0 10-.752 1.298.25.25 0 01.126.217v9.5a.25.25 0 01-.25.25h-8.5a.25.25 0 01-.25-.25v-9.5a.25.25 0 01.126-.217z"></path>
</svg>
      <svg aria-hidden="true" viewBox="0 0 16 16" version="1.1" data-view-component="true" height="16" width="16" class="octicon octicon-check js-clipboard-check-icon color-text-success d-none m-2">
    <path fill-rule="evenodd" d="M13.78 4.22a.75.75 0 010 1.06l-7.25 7.25a.75.75 0 01-1.06 0L2.22 9.28a.75.75 0 011.06-1.06L6 10.94l6.72-6.72a.75.75 0 011.06 0z"></path>
</svg>
    </clipboard-copy>
  </div></div>
<h3>
<a id="user-content-haftungsausschluss" class="anchor" href="#haftungsausschluss" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M7.775 3.275a.75.75 0 001.06 1.06l1.25-1.25a2 2 0 112.83 2.83l-2.5 2.5a2 2 0 01-2.83 0 .75.75 0 00-1.06 1.06 3.5 3.5 0 004.95 0l2.5-2.5a3.5 3.5 0 00-4.95-4.95l-1.25 1.25zm-4.69 9.64a2 2 0 010-2.83l2.5-2.5a2 2 0 012.83 0 .75.75 0 001.06-1.06 3.5 3.5 0 00-4.95 0l-2.5 2.5a3.5 3.5 0 004.95 4.95l1.25-1.25a.75.75 0 00-1.06-1.06l-1.25 1.25a2 2 0 01-2.83 0z"></path></svg></a>Disclaimer of liability </h3>
<p>RASPBERRMATIC IS PROVIDED WITHOUT ANY WARRANTY, EXPRESS OR IMPLIED, INCLUDING THE WARRANTY FOR USE FOR THE INTENDED OR PARTICULAR PURPOSE, BUT NOT LIMITED TO ANY INFRINGEMENT.  IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDER BE LIABLE FOR ANY DAMAGE OR OTHER CLAIMS, WHETHER AS A RESULT OF THE PERFORMANCE OF A CONTRACT, DELICATE OR OTHERWISE IN CONNECTION WITH THE SOFTWARE OR OTHER USE OF THE SOFTWARE </p>
<h2>
<a id="user-content-kommerzieller-vertrieb" class="anchor" href="#kommerzieller-vertrieb" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M7.775 3.275a.75.75 0 001.06 1.06l1.25-1.25a2 2 0 112.83 2.83l-2.5 2.5a2 2 0 01-2.83 0 .75.75 0 00-1.06 1.06 3.5 3.5 0 004.95 0l2.5-2.5a3.5 3.5 0 00-4.95-4.95l-1.25 1.25zm-4.69 9.64a2 2 0 010-2.83l2.5-2.5a2 2 0 012.83 0 .75.75 0 001.06-1.06 3.5 3.5 0 00-4.95 0l-2.5 2.5a3.5 3.5 0 004.95 4.95l1.25-1.25a.75.75 0 00-1.06-1.06l-1.25 1.25a2 2 0 01-2.83 0z"></path></svg></a>Commercial distribution </h2>
<p>RaspberryMatic is a free OpenSource software project that, in accordance with the Apache 2.0 license, legally allows commercial reuse or marketing.  It should also be mentioned here, however, that the commercial offers for the purchase of a complete "RaspberryMatic CCU center", which are now widely available on the Internet, are in no way coordinated with the developers of RaspberryMatic or even have any financial interests in the respective sales of such complete RaspberryMatic packages exist. </p>
<p>Furthermore, the RaspberryMatic developers (also in accordance with the Apache 2.0 license) exclude any liability towards the buyer of such commercially distributed RaspberryMatic central units and reserve the right to refuse any support / help requests by stating that there are no commercially acquired central solutions A guarantee for the correct function can be given if the official RaspberryMatic versions were not installed independently. </p>
              </div>