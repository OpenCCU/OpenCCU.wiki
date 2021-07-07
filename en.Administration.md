<div class="markdown-body">
                <h2>
<a id="user-content-firmware-updateupgrade" class="anchor" href="#firmware-updateupgrade" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M7.775 3.275a.75.75 0 001.06 1.06l1.25-1.25a2 2 0 112.83 2.83l-2.5 2.5a2 2 0 01-2.83 0 .75.75 0 00-1.06 1.06 3.5 3.5 0 004.95 0l2.5-2.5a3.5 3.5 0 00-4.95-4.95l-1.25 1.25zm-4.69 9.64a2 2 0 010-2.83l2.5-2.5a2 2 0 012.83 0 .75.75 0 001.06-1.06 3.5 3.5 0 00-4.95 0l-2.5 2.5a3.5 3.5 0 004.95 4.95l1.25-1.25a.75.75 0 00-1.06-1.06l-1.25 1.25a2 2 0 01-2.83 0z"></path></svg></a>Firmware Update/Upgrade </h2>
<h3>
<a id="user-content-firmware-update-via-webui" class="anchor" href="#firmware-update-via-webui" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M7.775 3.275a.75.75 0 001.06 1.06l1.25-1.25a2 2 0 112.83 2.83l-2.5 2.5a2 2 0 01-2.83 0 .75.75 0 00-1.06 1.06 3.5 3.5 0 004.95 0l2.5-2.5a3.5 3.5 0 00-4.95-4.95l-1.25 1.25zm-4.69 9.64a2 2 0 010-2.83l2.5-2.5a2 2 0 012.83 0 .75.75 0 001.06-1.06 3.5 3.5 0 00-4.95 0l-2.5 2.5a3.5 3.5 0 004.95 4.95l1.25-1.25a.75.75 0 00-1.06-1.06l-1.25 1.25a2 2 0 01-2.83 0z"></path></svg></a>Firmware-Update via WebUI </h3>
<p><em>The most important point first: </em>before every firmware update / upgrade <a href="#backup--restore">create a backup </a>and keep it safe. </p>
<p>A regular firmware update / upgrade takes place analogously to the CCU2 or CCU3 as follows: </p>
<ol>
<li>
<p>Log in to the old RaspberryMatic version using the WebUI and under <em>Settings -&gt; Control Panel -&gt; Security -&gt; Create </em>Backup, perform a backup of the current settings / configuration, etc. and the downloaded <code>*.sbk</code>Keep the file safe. </p>
</li>
<li>
<p>Via <em>Settings -&gt; Control Panel -&gt; Central Maintenance -&gt; Download </em>you get to the <a href="https://github.com/jens-maus/RaspberryMatic/releases/latest">download page </a>for the updates. Download the appropriate update file there. </p>
<p><strong>Attention: </strong>Be sure to download the correct version for the platform you are using. </p>
</li>
<li>
<p>Under <em>Settings -&gt; Control Panel -&gt; Central Maintenance -&gt; Select downloaded software, select </em>the zip file and then below <em>Upload </em>press . </p>
<p><strong>Warning: make </strong>sure that really the <code>*.zip</code>File is uploaded and not an unpacked archive or something similar. </p>
</li>
<li>
<p>Now, depending on the network connection, it can take up to 30 - 60 minutes until the update has been transferred to the RaspberryMatic. </p>
<p><strong>Warning: </strong>Do not close the browser or reload the page. </p>
</li>
<li>
<p>When the upload is finished you can by pressing <em>start Start Update </em>the actual update . This can also take several minutes and sometimes force several restarts. Here, however, you can refresh the currently displayed WebUI after a few minutes if necessary and should then come to a text output that shows the status of the firmware update or you are asked to wait until RaspberryMatic has been restarted. </p>
</li>
<li>
<p>After the update, the login screen of the WebUI greets you again at some point.  Another indicator of a restarted system is the RaspberryPi or Tinkerboard's green LED on the board itself (not on the radio module), which flashes regularly in the so-called "Heartbeat" mode when the system is ready for operation.  With the NUC or OVA variant, a look at the console may help. </p>
</li>
</ol>
<p>If there are display or function errors in the WebUI after the update, the browser cache should be deleted. </p>
<h3>
<a id="user-content-vorgehen-bei-fehlgeschlagenem-updateupgrade" class="anchor" href="#vorgehen-bei-fehlgeschlagenem-updateupgrade" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M7.775 3.275a.75.75 0 001.06 1.06l1.25-1.25a2 2 0 112.83 2.83l-2.5 2.5a2 2 0 01-2.83 0 .75.75 0 00-1.06 1.06 3.5 3.5 0 004.95 0l2.5-2.5a3.5 3.5 0 00-4.95-4.95l-1.25 1.25zm-4.69 9.64a2 2 0 010-2.83l2.5-2.5a2 2 0 012.83 0 .75.75 0 001.06-1.06 3.5 3.5 0 00-4.95 0l-2.5 2.5a3.5 3.5 0 004.95 4.95l1.25-1.25a.75.75 0 00-1.06-1.06l-1.25 1.25a2 2 0 01-2.83 0z"></path></svg></a>What to do if the update / upgrade fails </h3>
<p>If, contrary to expectations, the firmware update / upgrade should go wrong or cannot be carried out, the update can also be carried out using the so-called "recovery system" without any problems. This can be reached by using the button <em>Settings -&gt; Control Panel -&gt; Central Maintenance -&gt; Restart in Recovery Mode) </em>to restart the system. After that it should then be normally accessible via web browser, but show a different WebUI where you can then also do administrative things in order to have a firmware update / upgrade carried out. </p>
<p>If this update / upgrade path also fails, you always have the option to as with a <a href="Installation">new installation </a>proceed (with Raspberry Pi and Tinkerboard it is best to use a new SD card, with OVA, if necessary, create a new VM) to then when RaspberryMatic has started up, the previously safely stored backup can be restored via <em>Settings -&gt; Control Panel -&gt; Security -&gt; Backup </em>. </p>
<h2>
<a id="user-content-backup--restore" class="anchor" href="#backup--restore" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M7.775 3.275a.75.75 0 001.06 1.06l1.25-1.25a2 2 0 112.83 2.83l-2.5 2.5a2 2 0 01-2.83 0 .75.75 0 00-1.06 1.06 3.5 3.5 0 004.95 0l2.5-2.5a3.5 3.5 0 00-4.95-4.95l-1.25 1.25zm-4.69 9.64a2 2 0 010-2.83l2.5-2.5a2 2 0 012.83 0 .75.75 0 001.06-1.06 3.5 3.5 0 00-4.95 0l-2.5 2.5a3.5 3.5 0 004.95 4.95l1.25-1.25a.75.75 0 00-1.06-1.06l-1.25 1.25a2 2 0 01-2.83 0z"></path></svg></a>Backup &amp; Restore </h2>
<p>A backup contains all usage / configuration data of the RaspberryMatic (programs, settings, etc.) as well as all installed CCU add-ons.
 With a restored backup, a functioning state can be quickly restored. </p>
<p><em>NOTE: </em>
 Backups should be carried out regularly - at least before and after major changes or before every update to a new version. </p>
<h3>
<a id="user-content-backup" class="anchor" href="#backup" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M7.775 3.275a.75.75 0 001.06 1.06l1.25-1.25a2 2 0 112.83 2.83l-2.5 2.5a2 2 0 01-2.83 0 .75.75 0 00-1.06 1.06 3.5 3.5 0 004.95 0l2.5-2.5a3.5 3.5 0 00-4.95-4.95l-1.25 1.25zm-4.69 9.64a2 2 0 010-2.83l2.5-2.5a2 2 0 012.83 0 .75.75 0 001.06-1.06 3.5 3.5 0 00-4.95 0l-2.5 2.5a3.5 3.5 0 004.95 4.95l1.25-1.25a.75.75 0 00-1.06-1.06l-1.25 1.25a2 2 0 01-2.83 0z"></path></svg></a>Backup </h3>
<h4>
<a id="user-content-manuelles-backup-via-webui" class="anchor" href="#manuelles-backup-via-webui" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M7.775 3.275a.75.75 0 001.06 1.06l1.25-1.25a2 2 0 112.83 2.83l-2.5 2.5a2 2 0 01-2.83 0 .75.75 0 00-1.06 1.06 3.5 3.5 0 004.95 0l2.5-2.5a3.5 3.5 0 00-4.95-4.95l-1.25 1.25zm-4.69 9.64a2 2 0 010-2.83l2.5-2.5a2 2 0 012.83 0 .75.75 0 001.06-1.06 3.5 3.5 0 00-4.95 0l-2.5 2.5a3.5 3.5 0 004.95 4.95l1.25-1.25a.75.75 0 00-1.06-1.06l-1.25 1.25a2 2 0 01-2.83 0z"></path></svg></a>Manual backup via WebUI </h4>
<ol>
<li>
<p>Log into the WebUI </p>
</li>
<li>
<p>to <em>Settings -&gt; Control Panel -&gt; Security </em>Navigate </p>
</li>
<li>
<p>On the button <code>Backup erstellen</code>to press </p>
<p>Depending on the size of the backup and the hardware used, the RaspberryMatic will now need a few seconds to several minutes to create the backup in the background and then send it to the browser.  The WebUI or the browser tab should not be left during this time. </p>
</li>
<li>
<p>When the backup has been created, the browser offers it for download and it can be stored safely </p>
</li>
</ol>
<h3>
<a id="user-content-manuelles-backup-via-kommandozeile-ssh" class="anchor" href="#manuelles-backup-via-kommandozeile-ssh" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M7.775 3.275a.75.75 0 001.06 1.06l1.25-1.25a2 2 0 112.83 2.83l-2.5 2.5a2 2 0 01-2.83 0 .75.75 0 00-1.06 1.06 3.5 3.5 0 004.95 0l2.5-2.5a3.5 3.5 0 00-4.95-4.95l-1.25 1.25zm-4.69 9.64a2 2 0 010-2.83l2.5-2.5a2 2 0 012.83 0 .75.75 0 001.06-1.06 3.5 3.5 0 00-4.95 0l-2.5 2.5a3.5 3.5 0 004.95 4.95l1.25-1.25a.75.75 0 00-1.06-1.06l-1.25 1.25a2 2 0 01-2.83 0z"></path></svg></a>Manual backup via command line (SSH) </h3>
<p>Either a USB stick with a supported file system should be plugged in here beforehand or a backup storage device should be mounted in some other way (e.g. a NAS via NFS). </p>
<ol>
<li>
<p>If you have not already done so, SSH via the WebUI <em>Settings -&gt; Control Panel -&gt; Security </em>activate and set a password </p>
</li>
<li>
<p>Log in as a user <code>root</code>via SSH or directly on the console </p>
</li>
<li>
<p>The following command can be used to create a backup to the mounted target: </p>
<p><code>/bin/createBackup.sh &lt;BACKUPDIR&gt;</code></p>
<p>In which <code>&lt;BACKUPDIR&gt;</code>through the actual path, e.g. <code>/mnt/usb0</code>, needs to be replaced. </p>
</li>
</ol>
<h3>
<a id="user-content-automatisches-backup-cronbackup-auf-usb-stick--nas-laufwerk" class="anchor" href="#automatisches-backup-cronbackup-auf-usb-stick--nas-laufwerk" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M7.775 3.275a.75.75 0 001.06 1.06l1.25-1.25a2 2 0 112.83 2.83l-2.5 2.5a2 2 0 01-2.83 0 .75.75 0 00-1.06 1.06 3.5 3.5 0 004.95 0l2.5-2.5a3.5 3.5 0 00-4.95-4.95l-1.25 1.25zm-4.69 9.64a2 2 0 010-2.83l2.5-2.5a2 2 0 012.83 0 .75.75 0 001.06-1.06 3.5 3.5 0 00-4.95 0l-2.5 2.5a3.5 3.5 0 004.95 4.95l1.25-1.25a.75.75 0 00-1.06-1.06l-1.25 1.25a2 2 0 01-2.83 0z"></path></svg></a>Automatic backup (CronBackup) on USB stick / NAS drive </h3>
<p>If a USB stick is permanently connected to the RaspberryMatic and formatted with a supported file system such as FAT32, NTFS, EXT4 or F2FS, a backup is automatically created on the USB stick every night at 00:07 and stored there.  If this function is not required, you can do this by creating an empty file <code>/etc/config/NoCronBackup</code>deactivate this automatic, nightly backup.  In addition to this, in a file <code>/etc/config/CronBackupPath</code>Specify an alternative path where the nightly backup should be saved.  This is useful, for example, if you have connected your NAS system to RaspberryMatic via NFS or CIFS anyway and want to store the nightly backup there.  By default, a rotation time of 30 days is set for this so-called "CronBackup".  This means that after 30 nightly backups have taken place, it will overwrite the oldest file accordingly.  If you want to change this time span, you can do this in the file <code>/etc/config/CronBackupMaxBackups</code>deposit.  Entering a 0 in this file will ensure that an infinite number of backups are stored in the specified path and that no automatic deletion is carried out. </p>
<h2>
<a id="user-content-restore--wiederherstellung" class="anchor" href="#restore--wiederherstellung" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M7.775 3.275a.75.75 0 001.06 1.06l1.25-1.25a2 2 0 112.83 2.83l-2.5 2.5a2 2 0 01-2.83 0 .75.75 0 00-1.06 1.06 3.5 3.5 0 004.95 0l2.5-2.5a3.5 3.5 0 00-4.95-4.95l-1.25 1.25zm-4.69 9.64a2 2 0 010-2.83l2.5-2.5a2 2 0 012.83 0 .75.75 0 001.06-1.06 3.5 3.5 0 00-4.95 0l-2.5 2.5a3.5 3.5 0 004.95 4.95l1.25-1.25a.75.75 0 00-1.06-1.06l-1.25 1.25a2 2 0 01-2.83 0z"></path></svg></a>Restore / recovery </h2>
<h3>
<a id="user-content-restore-via-webui" class="anchor" href="#restore-via-webui" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M7.775 3.275a.75.75 0 001.06 1.06l1.25-1.25a2 2 0 112.83 2.83l-2.5 2.5a2 2 0 01-2.83 0 .75.75 0 00-1.06 1.06 3.5 3.5 0 004.95 0l2.5-2.5a3.5 3.5 0 00-4.95-4.95l-1.25 1.25zm-4.69 9.64a2 2 0 010-2.83l2.5-2.5a2 2 0 012.83 0 .75.75 0 001.06-1.06 3.5 3.5 0 00-4.95 0l-2.5 2.5a3.5 3.5 0 004.95 4.95l1.25-1.25a.75.75 0 00-1.06-1.06l-1.25 1.25a2 2 0 01-2.83 0z"></path></svg></a>Restore via WebUI </h3>
<ol>
<li>Log into the WebUI </li>
<li>to <em>Settings -&gt; Control Panel -&gt; Security </em>Navigate </li>
<li>In the area <code>Backup-Verwaltung</code>via the button <code>Durchsuchen</code>select the desired backup file </li>
<li>By clicking on <code>Backup einspielen</code>start the restore process, it now takes a moment for the backup to be transferred to the RaspberryMatic
 Please note: If you have assigned your own "security key", this must now also be entered. </li>
<li>One click on <code>System-Backup einspielen</code>the RaspberryMatic restarts and takes over the previously selected backup. </li>
</ol>
<h3>
<a id="user-content-restore-via-kommandozeile-ssh" class="anchor" href="#restore-via-kommandozeile-ssh" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M7.775 3.275a.75.75 0 001.06 1.06l1.25-1.25a2 2 0 112.83 2.83l-2.5 2.5a2 2 0 01-2.83 0 .75.75 0 00-1.06 1.06 3.5 3.5 0 004.95 0l2.5-2.5a3.5 3.5 0 00-4.95-4.95l-1.25 1.25zm-4.69 9.64a2 2 0 010-2.83l2.5-2.5a2 2 0 012.83 0 .75.75 0 001.06-1.06 3.5 3.5 0 00-4.95 0l-2.5 2.5a3.5 3.5 0 004.95 4.95l1.25-1.25a.75.75 0 00-1.06-1.06l-1.25 1.25a2 2 0 01-2.83 0z"></path></svg></a>Restore via command line (SSH) </h3>
<p>The backup file must either be copied to the RaspberryMatic beforehand, e.g. via SCP, or it must be available on a directly connected data carrier such as a USB stick or NFS mount from the NAS. </p>
<ol>
<li>Via SSH access (user: <code>root</code>) log in </li>
<li>Run the following command:
 <code>/bin/restoreBackup.sh &lt;PFAD_ZUM_BACKUP&gt;</code>
also z.B.  <code>/bin/restoreBackup.sh /mnt/usb0/Raspberrymatic-3.51.6.20200621-2020-07-22-0110.sbk</code>for a backup from the connected USB stick. </li>
<li>After a successful restore, restart using the command <code>reboot</code>carry out </li>
</ol>
<p>Then RaspberryMatic should restart and the selected backup should have been restored accordingly. </p>
<h2>
<a id="user-content-ccu-addons--zusatzsoftware" class="anchor" href="#ccu-addons--zusatzsoftware" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M7.775 3.275a.75.75 0 001.06 1.06l1.25-1.25a2 2 0 112.83 2.83l-2.5 2.5a2 2 0 01-2.83 0 .75.75 0 00-1.06 1.06 3.5 3.5 0 004.95 0l2.5-2.5a3.5 3.5 0 00-4.95-4.95l-1.25 1.25zm-4.69 9.64a2 2 0 010-2.83l2.5-2.5a2 2 0 012.83 0 .75.75 0 001.06-1.06 3.5 3.5 0 00-4.95 0l-2.5 2.5a3.5 3.5 0 004.95 4.95l1.25-1.25a.75.75 0 00-1.06-1.06l-1.25 1.25a2 2 0 01-2.83 0z"></path></svg></a>CCU-Addons / Zusatzsoftware </h2>
<p>The following CCU add-on packages are fully compatible or only compatible with certain restrictions for the various hardware versions of RaspberryMatic: </p>
<table role="table">
<thead>
<tr>
<th>Addon </th>
<th align="center">min. <br>Version </th>
<th align="center">CCU3/ELV-Charly <br>RaspberryPi/Tinkerboard </th>
<th align="center">Virtual / OVA <br>intelNUC </th>
<th align="center">comment </th>
</tr>
</thead>
<tbody>
<tr>
<td><a href="https://github.com/jens-maus/cuxd/releases/latest">CUxD </a></td>
<td align="center">2.3.3 </td>
<td align="center"><img class="emoji" title=":heavy_check_mark:" alt=":heavy_check_mark:" src="https://camo.githubusercontent.com/bf2f3b385cdfd8be9c670a2b1e7a7de8b1dd306d9f2acc3ffa0874fc2f5127b9/68747470733a2f2f6769746875622e6769746875626173736574732e636f6d2f696d616765732f69636f6e732f656d6f6a692f756e69636f64652f323731342e706e67" data-canonical-src="https://github.githubassets.com/images/icons/emoji/unicode/2714.png" width="20" height="20" align="absmiddle"></td>
<td align="center"><img class="emoji" title=":heavy_check_mark:" alt=":heavy_check_mark:" src="https://camo.githubusercontent.com/bf2f3b385cdfd8be9c670a2b1e7a7de8b1dd306d9f2acc3ffa0874fc2f5127b9/68747470733a2f2f6769746875622e6769746875626173736574732e636f6d2f696d616765732f69636f6e732f656d6f6a692f756e69636f64652f323731342e706e67" data-canonical-src="https://github.githubassets.com/images/icons/emoji/unicode/2714.png" width="20" height="20" align="absmiddle"></td>
<td align="center">Special version for x86 (intelNUC + virtual) </td>
</tr>
<tr>
<td><a href="https://github.com/jens-maus/XML-API/releases/latest">XML-API </a></td>
<td align="center">1.2.0 </td>
<td align="center"><img class="emoji" title=":heavy_check_mark:" alt=":heavy_check_mark:" src="https://camo.githubusercontent.com/bf2f3b385cdfd8be9c670a2b1e7a7de8b1dd306d9f2acc3ffa0874fc2f5127b9/68747470733a2f2f6769746875622e6769746875626173736574732e636f6d2f696d616765732f69636f6e732f656d6f6a692f756e69636f64652f323731342e706e67" data-canonical-src="https://github.githubassets.com/images/icons/emoji/unicode/2714.png" width="20" height="20" align="absmiddle"></td>
<td align="center"><img class="emoji" title=":heavy_check_mark:" alt=":heavy_check_mark:" src="https://camo.githubusercontent.com/bf2f3b385cdfd8be9c670a2b1e7a7de8b1dd306d9f2acc3ffa0874fc2f5127b9/68747470733a2f2f6769746875622e6769746875626173736574732e636f6d2f696d616765732f69636f6e732f656d6f6a692f756e69636f64652f323731342e706e67" data-canonical-src="https://github.githubassets.com/images/icons/emoji/unicode/2714.png" width="20" height="20" align="absmiddle"></td>
<td align="center"></td>
</tr>
<tr>
<td><a href="https://github.com/jens-maus/hm_pdetect/releases/latest">hm_pdetect </a></td>
<td align="center">1.7 </td>
<td align="center"><img class="emoji" title=":heavy_check_mark:" alt=":heavy_check_mark:" src="https://camo.githubusercontent.com/bf2f3b385cdfd8be9c670a2b1e7a7de8b1dd306d9f2acc3ffa0874fc2f5127b9/68747470733a2f2f6769746875622e6769746875626173736574732e636f6d2f696d616765732f69636f6e732f656d6f6a692f756e69636f64652f323731342e706e67" data-canonical-src="https://github.githubassets.com/images/icons/emoji/unicode/2714.png" width="20" height="20" align="absmiddle"></td>
<td align="center"><img class="emoji" title=":heavy_check_mark:" alt=":heavy_check_mark:" src="https://camo.githubusercontent.com/bf2f3b385cdfd8be9c670a2b1e7a7de8b1dd306d9f2acc3ffa0874fc2f5127b9/68747470733a2f2f6769746875622e6769746875626173736574732e636f6d2f696d616765732f69636f6e732f656d6f6a692f756e69636f64652f323731342e706e67" data-canonical-src="https://github.githubassets.com/images/icons/emoji/unicode/2714.png" width="20" height="20" align="absmiddle"></td>
<td align="center"></td>
</tr>
<tr>
<td><a href="https://github.com/jens-maus/hm_email/releases/latest">E-Mail Addon </a></td>
<td align="center">1.6.8c </td>
<td align="center"><img class="emoji" title=":heavy_check_mark:" alt=":heavy_check_mark:" src="https://camo.githubusercontent.com/bf2f3b385cdfd8be9c670a2b1e7a7de8b1dd306d9f2acc3ffa0874fc2f5127b9/68747470733a2f2f6769746875622e6769746875626173736574732e636f6d2f696d616765732f69636f6e732f656d6f6a692f756e69636f64652f323731342e706e67" data-canonical-src="https://github.githubassets.com/images/icons/emoji/unicode/2714.png" width="20" height="20" align="absmiddle"></td>
<td align="center"><img class="emoji" title=":heavy_check_mark:" alt=":heavy_check_mark:" src="https://camo.githubusercontent.com/bf2f3b385cdfd8be9c670a2b1e7a7de8b1dd306d9f2acc3ffa0874fc2f5127b9/68747470733a2f2f6769746875622e6769746875626173736574732e636f6d2f696d616765732f69636f6e732f656d6f6a692f756e69636f64652f323731342e706e67" data-canonical-src="https://github.githubassets.com/images/icons/emoji/unicode/2714.png" width="20" height="20" align="absmiddle"></td>
<td align="center"></td>
</tr>
<tr>
<td><a href="https://github.com/homematic-community/CUxD-Highcharts/releases/latest">CUxD-Highcharts </a></td>
<td align="center">1.4.5 </td>
<td align="center"><img class="emoji" title=":heavy_check_mark:" alt=":heavy_check_mark:" src="https://camo.githubusercontent.com/bf2f3b385cdfd8be9c670a2b1e7a7de8b1dd306d9f2acc3ffa0874fc2f5127b9/68747470733a2f2f6769746875622e6769746875626173736574732e636f6d2f696d616765732f69636f6e732f656d6f6a692f756e69636f64652f323731342e706e67" data-canonical-src="https://github.githubassets.com/images/icons/emoji/unicode/2714.png" width="20" height="20" align="absmiddle"></td>
<td align="center"><img class="emoji" title=":heavy_check_mark:" alt=":heavy_check_mark:" src="https://camo.githubusercontent.com/bf2f3b385cdfd8be9c670a2b1e7a7de8b1dd306d9f2acc3ffa0874fc2f5127b9/68747470733a2f2f6769746875622e6769746875626173736574732e636f6d2f696d616765732f69636f6e732f656d6f6a692f756e69636f64652f323731342e706e67" data-canonical-src="https://github.githubassets.com/images/icons/emoji/unicode/2714.png" width="20" height="20" align="absmiddle"></td>
<td align="center"></td>
</tr>
<tr>
<td><a href="https://github.com/homematic-community/hq-webui/releases/latest">HQ-WebUI </a></td>
<td align="center">2.5.7 </td>
<td align="center"><img class="emoji" title=":heavy_check_mark:" alt=":heavy_check_mark:" src="https://camo.githubusercontent.com/bf2f3b385cdfd8be9c670a2b1e7a7de8b1dd306d9f2acc3ffa0874fc2f5127b9/68747470733a2f2f6769746875622e6769746875626173736574732e636f6d2f696d616765732f69636f6e732f656d6f6a692f756e69636f64652f323731342e706e67" data-canonical-src="https://github.githubassets.com/images/icons/emoji/unicode/2714.png" width="20" height="20" align="absmiddle"></td>
<td align="center"><img class="emoji" title=":heavy_check_mark:" alt=":heavy_check_mark:" src="https://camo.githubusercontent.com/bf2f3b385cdfd8be9c670a2b1e7a7de8b1dd306d9f2acc3ffa0874fc2f5127b9/68747470733a2f2f6769746875622e6769746875626173736574732e636f6d2f696d616765732f69636f6e732f656d6f6a692f756e69636f64652f323731342e706e67" data-canonical-src="https://github.githubassets.com/images/icons/emoji/unicode/2714.png" width="20" height="20" align="absmiddle"></td>
<td align="center"></td>
</tr>
<tr>
<td><a href="https://github.com/jens-maus/dbaccess/releases/latest">DB-Access </a></td>
<td align="center">2.0b4 </td>
<td align="center"><img class="emoji" title=":heavy_check_mark:" alt=":heavy_check_mark:" src="https://camo.githubusercontent.com/bf2f3b385cdfd8be9c670a2b1e7a7de8b1dd306d9f2acc3ffa0874fc2f5127b9/68747470733a2f2f6769746875622e6769746875626173736574732e636f6d2f696d616765732f69636f6e732f656d6f6a692f756e69636f64652f323731342e706e67" data-canonical-src="https://github.githubassets.com/images/icons/emoji/unicode/2714.png" width="20" height="20" align="absmiddle"></td>
<td align="center"><img class="emoji" title=":heavy_check_mark:" alt=":heavy_check_mark:" src="https://camo.githubusercontent.com/bf2f3b385cdfd8be9c670a2b1e7a7de8b1dd306d9f2acc3ffa0874fc2f5127b9/68747470733a2f2f6769746875622e6769746875626173736574732e636f6d2f696d616765732f69636f6e732f656d6f6a692f756e69636f64652f323731342e706e67" data-canonical-src="https://github.githubassets.com/images/icons/emoji/unicode/2714.png" width="20" height="20" align="absmiddle"></td>
<td align="center"></td>
</tr>
<tr>
<td><a href="https://github.com/jens-maus/quickaccess/releases/latest">QuickAccess </a></td>
<td align="center">2.1b3 </td>
<td align="center"><img class="emoji" title=":heavy_check_mark:" alt=":heavy_check_mark:" src="https://camo.githubusercontent.com/bf2f3b385cdfd8be9c670a2b1e7a7de8b1dd306d9f2acc3ffa0874fc2f5127b9/68747470733a2f2f6769746875622e6769746875626173736574732e636f6d2f696d616765732f69636f6e732f656d6f6a692f756e69636f64652f323731342e706e67" data-canonical-src="https://github.githubassets.com/images/icons/emoji/unicode/2714.png" width="20" height="20" align="absmiddle"></td>
<td align="center"><img class="emoji" title=":heavy_check_mark:" alt=":heavy_check_mark:" src="https://camo.githubusercontent.com/bf2f3b385cdfd8be9c670a2b1e7a7de8b1dd306d9f2acc3ffa0874fc2f5127b9/68747470733a2f2f6769746875622e6769746875626173736574732e636f6d2f696d616765732f69636f6e732f656d6f6a692f756e69636f64652f323731342e706e67" data-canonical-src="https://github.githubassets.com/images/icons/emoji/unicode/2714.png" width="20" height="20" align="absmiddle"></td>
<td align="center"></td>
</tr>
<tr>
<td><a href="https://github.com/litti/scriptparser/releases/latest">Script-Parser </a></td>
<td align="center">1.8 </td>
<td align="center"><img class="emoji" title=":heavy_check_mark:" alt=":heavy_check_mark:" src="https://camo.githubusercontent.com/bf2f3b385cdfd8be9c670a2b1e7a7de8b1dd306d9f2acc3ffa0874fc2f5127b9/68747470733a2f2f6769746875622e6769746875626173736574732e636f6d2f696d616765732f69636f6e732f656d6f6a692f756e69636f64652f323731342e706e67" data-canonical-src="https://github.githubassets.com/images/icons/emoji/unicode/2714.png" width="20" height="20" align="absmiddle"></td>
<td align="center"><img class="emoji" title=":heavy_check_mark:" alt=":heavy_check_mark:" src="https://camo.githubusercontent.com/bf2f3b385cdfd8be9c670a2b1e7a7de8b1dd306d9f2acc3ffa0874fc2f5127b9/68747470733a2f2f6769746875622e6769746875626173736574732e636f6d2f696d616765732f69636f6e732f656d6f6a692f756e69636f64652f323731342e706e67" data-canonical-src="https://github.githubassets.com/images/icons/emoji/unicode/2714.png" width="20" height="20" align="absmiddle"></td>
<td align="center"></td>
</tr>
<tr>
<td><a href="https://github.com/ldittmar81/webmatic/releases/latest">WebMatic </a></td>
<td align="center">2.2.3 </td>
<td align="center"><img class="emoji" title=":heavy_check_mark:" alt=":heavy_check_mark:" src="https://camo.githubusercontent.com/bf2f3b385cdfd8be9c670a2b1e7a7de8b1dd306d9f2acc3ffa0874fc2f5127b9/68747470733a2f2f6769746875622e6769746875626173736574732e636f6d2f696d616765732f69636f6e732f656d6f6a692f756e69636f64652f323731342e706e67" data-canonical-src="https://github.githubassets.com/images/icons/emoji/unicode/2714.png" width="20" height="20" align="absmiddle"></td>
<td align="center"><img class="emoji" title=":heavy_check_mark:" alt=":heavy_check_mark:" src="https://camo.githubusercontent.com/bf2f3b385cdfd8be9c670a2b1e7a7de8b1dd306d9f2acc3ffa0874fc2f5127b9/68747470733a2f2f6769746875622e6769746875626173736574732e636f6d2f696d616765732f69636f6e732f656d6f6a692f756e69636f64652f323731342e706e67" data-canonical-src="https://github.githubassets.com/images/icons/emoji/unicode/2714.png" width="20" height="20" align="absmiddle"></td>
<td align="center"></td>
</tr>
<tr>
<td><a href="https://github.com/jens-maus/hm-sonos/releases/latest">Sonos-Player </a></td>
<td align="center">2.7 </td>
<td align="center"><img class="emoji" title=":heavy_check_mark:" alt=":heavy_check_mark:" src="https://camo.githubusercontent.com/bf2f3b385cdfd8be9c670a2b1e7a7de8b1dd306d9f2acc3ffa0874fc2f5127b9/68747470733a2f2f6769746875622e6769746875626173736574732e636f6d2f696d616765732f69636f6e732f656d6f6a692f756e69636f64652f323731342e706e67" data-canonical-src="https://github.githubassets.com/images/icons/emoji/unicode/2714.png" width="20" height="20" align="absmiddle"></td>
<td align="center"><img class="emoji" title=":heavy_check_mark:" alt=":heavy_check_mark:" src="https://camo.githubusercontent.com/bf2f3b385cdfd8be9c670a2b1e7a7de8b1dd306d9f2acc3ffa0874fc2f5127b9/68747470733a2f2f6769746875622e6769746875626173736574732e636f6d2f696d616765732f69636f6e732f656d6f6a692f756e69636f64652f323731342e706e67" data-canonical-src="https://github.githubassets.com/images/icons/emoji/unicode/2714.png" width="20" height="20" align="absmiddle"></td>
<td align="center"></td>
</tr>
<tr>
<td><a href="https://github.com/owagner/hm2mqtt/releases/latest">hm2mqtt </a></td>
<td align="center">0.18d </td>
<td align="center"><img class="emoji" title=":heavy_check_mark:" alt=":heavy_check_mark:" src="https://camo.githubusercontent.com/bf2f3b385cdfd8be9c670a2b1e7a7de8b1dd306d9f2acc3ffa0874fc2f5127b9/68747470733a2f2f6769746875622e6769746875626173736574732e636f6d2f696d616765732f69636f6e732f656d6f6a692f756e69636f64652f323731342e706e67" data-canonical-src="https://github.githubassets.com/images/icons/emoji/unicode/2714.png" width="20" height="20" align="absmiddle"></td>
<td align="center"><img class="emoji" title=":heavy_check_mark:" alt=":heavy_check_mark:" src="https://camo.githubusercontent.com/bf2f3b385cdfd8be9c670a2b1e7a7de8b1dd306d9f2acc3ffa0874fc2f5127b9/68747470733a2f2f6769746875622e6769746875626173736574732e636f6d2f696d616765732f69636f6e732f656d6f6a692f756e69636f64652f323731342e706e67" data-canonical-src="https://github.githubassets.com/images/icons/emoji/unicode/2714.png" width="20" height="20" align="absmiddle"></td>
<td align="center"></td>
</tr>
<tr>
<td><a href="https://github.com/mdzio/ccu-historian/releases/latest">CCU-History </a></td>
<td align="center">2.4.0 </td>
<td align="center"><img class="emoji" title=":heavy_check_mark:" alt=":heavy_check_mark:" src="https://camo.githubusercontent.com/bf2f3b385cdfd8be9c670a2b1e7a7de8b1dd306d9f2acc3ffa0874fc2f5127b9/68747470733a2f2f6769746875622e6769746875626173736574732e636f6d2f696d616765732f69636f6e732f656d6f6a692f756e69636f64652f323731342e706e67" data-canonical-src="https://github.githubassets.com/images/icons/emoji/unicode/2714.png" width="20" height="20" align="absmiddle"></td>
<td align="center"><img class="emoji" title=":heavy_check_mark:" alt=":heavy_check_mark:" src="https://camo.githubusercontent.com/bf2f3b385cdfd8be9c670a2b1e7a7de8b1dd306d9f2acc3ffa0874fc2f5127b9/68747470733a2f2f6769746875622e6769746875626173736574732e636f6d2f696d616765732f69636f6e732f656d6f6a692f756e69636f64652f323731342e706e67" data-canonical-src="https://github.githubassets.com/images/icons/emoji/unicode/2714.png" width="20" height="20" align="absmiddle"></td>
<td align="center"></td>
</tr>
<tr>
<td><a href="https://github.com/j-a-n/homematic-addon-hue">Philipe HUE Addon </a></td>
<td align="center">2.1.13 </td>
<td align="center"><img class="emoji" title=":heavy_check_mark:" alt=":heavy_check_mark:" src="https://camo.githubusercontent.com/bf2f3b385cdfd8be9c670a2b1e7a7de8b1dd306d9f2acc3ffa0874fc2f5127b9/68747470733a2f2f6769746875622e6769746875626173736574732e636f6d2f696d616765732f69636f6e732f656d6f6a692f756e69636f64652f323731342e706e67" data-canonical-src="https://github.githubassets.com/images/icons/emoji/unicode/2714.png" width="20" height="20" align="absmiddle"></td>
<td align="center"><img class="emoji" title=":heavy_check_mark:" alt=":heavy_check_mark:" src="https://camo.githubusercontent.com/bf2f3b385cdfd8be9c670a2b1e7a7de8b1dd306d9f2acc3ffa0874fc2f5127b9/68747470733a2f2f6769746875622e6769746875626173736574732e636f6d2f696d616765732f69636f6e732f656d6f6a692f756e69636f64652f323731342e706e67" data-canonical-src="https://github.githubassets.com/images/icons/emoji/unicode/2714.png" width="20" height="20" align="absmiddle"></td>
<td align="center"></td>
</tr>
<tr>
<td><a href="https://github.com/j-a-n/homematic-addon-velux">Velux Addon </a></td>
<td align="center">0.9.15 </td>
<td align="center"><img class="emoji" title=":heavy_check_mark:" alt=":heavy_check_mark:" src="https://camo.githubusercontent.com/bf2f3b385cdfd8be9c670a2b1e7a7de8b1dd306d9f2acc3ffa0874fc2f5127b9/68747470733a2f2f6769746875622e6769746875626173736574732e636f6d2f696d616765732f69636f6e732f656d6f6a692f756e69636f64652f323731342e706e67" data-canonical-src="https://github.githubassets.com/images/icons/emoji/unicode/2714.png" width="20" height="20" align="absmiddle"></td>
<td align="center"><img class="emoji" title=":heavy_check_mark:" alt=":heavy_check_mark:" src="https://camo.githubusercontent.com/bf2f3b385cdfd8be9c670a2b1e7a7de8b1dd306d9f2acc3ffa0874fc2f5127b9/68747470733a2f2f6769746875622e6769746875626173736574732e636f6d2f696d616765732f69636f6e732f656d6f6a692f756e69636f64652f323731342e706e67" data-canonical-src="https://github.githubassets.com/images/icons/emoji/unicode/2714.png" width="20" height="20" align="absmiddle"></td>
<td align="center"></td>
</tr>
<tr>
<td><a href="https://github.com/j-a-n/homematic-addon-lgtv">LGTV Addon </a></td>
<td align="center">0.8.12 </td>
<td align="center"><img class="emoji" title=":heavy_check_mark:" alt=":heavy_check_mark:" src="https://camo.githubusercontent.com/bf2f3b385cdfd8be9c670a2b1e7a7de8b1dd306d9f2acc3ffa0874fc2f5127b9/68747470733a2f2f6769746875622e6769746875626173736574732e636f6d2f696d616765732f69636f6e732f656d6f6a692f756e69636f64652f323731342e706e67" data-canonical-src="https://github.githubassets.com/images/icons/emoji/unicode/2714.png" width="20" height="20" align="absmiddle"></td>
<td align="center"><img class="emoji" title=":heavy_check_mark:" alt=":heavy_check_mark:" src="https://camo.githubusercontent.com/bf2f3b385cdfd8be9c670a2b1e7a7de8b1dd306d9f2acc3ffa0874fc2f5127b9/68747470733a2f2f6769746875622e6769746875626173736574732e636f6d2f696d616765732f69636f6e732f656d6f6a692f756e69636f64652f323731342e706e67" data-canonical-src="https://github.githubassets.com/images/icons/emoji/unicode/2714.png" width="20" height="20" align="absmiddle"></td>
<td align="center"></td>
</tr>
<tr>
<td><a href="https://www.cl-control.de/software/downloads.html" rel="nofollow">homeputer CL Studio </a></td>
<td align="center">? </td>
<td align="center"><img class="emoji" title=":heavy_check_mark:" alt=":heavy_check_mark:" src="https://camo.githubusercontent.com/bf2f3b385cdfd8be9c670a2b1e7a7de8b1dd306d9f2acc3ffa0874fc2f5127b9/68747470733a2f2f6769746875622e6769746875626173736574732e636f6d2f696d616765732f69636f6e732f656d6f6a692f756e69636f64652f323731342e706e67" data-canonical-src="https://github.githubassets.com/images/icons/emoji/unicode/2714.png" width="20" height="20" align="absmiddle"></td>
<td align="center"><img class="emoji" title=":heavy_exclamation_mark:" alt=":heavy_exclamation_mark:" src="https://camo.githubusercontent.com/7e7aa9d49d8732005cdd4e6d7d47b02a86c711813fd261281d740b1ba6965ea7/68747470733a2f2f6769746875622e6769746875626173736574732e636f6d2f696d616765732f69636f6e732f656d6f6a692f756e69636f64652f323735372e706e67" data-canonical-src="https://github.githubassets.com/images/icons/emoji/unicode/2757.png" width="20" height="20" align="absmiddle"></td>
<td align="center"></td>
</tr>
<tr>
<td><a href="https://github.com/litti/hm-print/releases/latest">Print / ProgrammeDrucken </a></td>
<td align="center">2.1 </td>
<td align="center"><img class="emoji" title=":heavy_check_mark:" alt=":heavy_check_mark:" src="https://camo.githubusercontent.com/bf2f3b385cdfd8be9c670a2b1e7a7de8b1dd306d9f2acc3ffa0874fc2f5127b9/68747470733a2f2f6769746875622e6769746875626173736574732e636f6d2f696d616765732f69636f6e732f656d6f6a692f756e69636f64652f323731342e706e67" data-canonical-src="https://github.githubassets.com/images/icons/emoji/unicode/2714.png" width="20" height="20" align="absmiddle"></td>
<td align="center"><img class="emoji" title=":heavy_check_mark:" alt=":heavy_check_mark:" src="https://camo.githubusercontent.com/bf2f3b385cdfd8be9c670a2b1e7a7de8b1dd306d9f2acc3ffa0874fc2f5127b9/68747470733a2f2f6769746875622e6769746875626173736574732e636f6d2f696d616765732f69636f6e732f656d6f6a692f756e69636f64652f323731342e706e67" data-canonical-src="https://github.githubassets.com/images/icons/emoji/unicode/2714.png" width="20" height="20" align="absmiddle"></td>
<td align="center"></td>
</tr>
<tr>
<td><a href="https://github.com/alexreinert/homematic_check_mk">Check-MK </a></td>
<td align="center">1.3.0 </td>
<td align="center"><img class="emoji" title=":heavy_check_mark:" alt=":heavy_check_mark:" src="https://camo.githubusercontent.com/bf2f3b385cdfd8be9c670a2b1e7a7de8b1dd306d9f2acc3ffa0874fc2f5127b9/68747470733a2f2f6769746875622e6769746875626173736574732e636f6d2f696d616765732f69636f6e732f656d6f6a692f756e69636f64652f323731342e706e67" data-canonical-src="https://github.githubassets.com/images/icons/emoji/unicode/2714.png" width="20" height="20" align="absmiddle"></td>
<td align="center"><img class="emoji" title=":heavy_check_mark:" alt=":heavy_check_mark:" src="https://camo.githubusercontent.com/bf2f3b385cdfd8be9c670a2b1e7a7de8b1dd306d9f2acc3ffa0874fc2f5127b9/68747470733a2f2f6769746875622e6769746875626173736574732e636f6d2f696d616765732f69636f6e732f656d6f6a692f756e69636f64652f323731342e706e67" data-canonical-src="https://github.githubassets.com/images/icons/emoji/unicode/2714.png" width="20" height="20" align="absmiddle"></td>
<td align="center">
<a href="https://checkmk.de/" rel="nofollow">Check-MK </a>Agent Plugin for monitoring the RaspberryMatic </td>
</tr>
<tr>
<td><a href="https://github.com/fhetty/hm-tools/releases/latest">hm-tools </a></td>
<td align="center">0.5.0 </td>
<td align="center"><img class="emoji" title=":heavy_check_mark:" alt=":heavy_check_mark:" src="https://camo.githubusercontent.com/bf2f3b385cdfd8be9c670a2b1e7a7de8b1dd306d9f2acc3ffa0874fc2f5127b9/68747470733a2f2f6769746875622e6769746875626173736574732e636f6d2f696d616765732f69636f6e732f656d6f6a692f756e69636f64652f323731342e706e67" data-canonical-src="https://github.githubassets.com/images/icons/emoji/unicode/2714.png" width="20" height="20" align="absmiddle"></td>
<td align="center"><img class="emoji" title=":heavy_check_mark:" alt=":heavy_check_mark:" src="https://camo.githubusercontent.com/bf2f3b385cdfd8be9c670a2b1e7a7de8b1dd306d9f2acc3ffa0874fc2f5127b9/68747470733a2f2f6769746875622e6769746875626173736574732e636f6d2f696d616765732f69636f6e732f656d6f6a692f756e69636f64652f323731342e706e67" data-canonical-src="https://github.githubassets.com/images/icons/emoji/unicode/2714.png" width="20" height="20" align="absmiddle"></td>
<td align="center"></td>
</tr>
<tr>
<td><a href="https://github.com/jp112sdl/JP-HB-Devices-addon/releases/latest">JB-HB-Devices </a></td>
<td align="center">- </td>
<td align="center"><img class="emoji" title=":heavy_check_mark:" alt=":heavy_check_mark:" src="https://camo.githubusercontent.com/bf2f3b385cdfd8be9c670a2b1e7a7de8b1dd306d9f2acc3ffa0874fc2f5127b9/68747470733a2f2f6769746875622e6769746875626173736574732e636f6d2f696d616765732f69636f6e732f656d6f6a692f756e69636f64652f323731342e706e67" data-canonical-src="https://github.githubassets.com/images/icons/emoji/unicode/2714.png" width="20" height="20" align="absmiddle"></td>
<td align="center"><img class="emoji" title=":heavy_check_mark:" alt=":heavy_check_mark:" src="https://camo.githubusercontent.com/bf2f3b385cdfd8be9c670a2b1e7a7de8b1dd306d9f2acc3ffa0874fc2f5127b9/68747470733a2f2f6769746875622e6769746875626173736574732e636f6d2f696d616765732f69636f6e732f656d6f6a692f756e69636f64652f323731342e706e67" data-canonical-src="https://github.githubassets.com/images/icons/emoji/unicode/2714.png" width="20" height="20" align="absmiddle"></td>
<td align="center"></td>
</tr>
<tr>
<td><a href="https://github.com/jp112sdl/Wettersensor/tree/master/Contrib/CCURM">HB-UW-Sen-THPL Universal sensor </a></td>
<td align="center">- </td>
<td align="center"><img class="emoji" title=":heavy_check_mark:" alt=":heavy_check_mark:" src="https://camo.githubusercontent.com/bf2f3b385cdfd8be9c670a2b1e7a7de8b1dd306d9f2acc3ffa0874fc2f5127b9/68747470733a2f2f6769746875622e6769746875626173736574732e636f6d2f696d616765732f69636f6e732f656d6f6a692f756e69636f64652f323731342e706e67" data-canonical-src="https://github.githubassets.com/images/icons/emoji/unicode/2714.png" width="20" height="20" align="absmiddle"></td>
<td align="center"><img class="emoji" title=":heavy_check_mark:" alt=":heavy_check_mark:" src="https://camo.githubusercontent.com/bf2f3b385cdfd8be9c670a2b1e7a7de8b1dd306d9f2acc3ffa0874fc2f5127b9/68747470733a2f2f6769746875622e6769746875626173736574732e636f6d2f696d616765732f69636f6e732f656d6f6a692f756e69636f64652f323731342e706e67" data-canonical-src="https://github.githubassets.com/images/icons/emoji/unicode/2714.png" width="20" height="20" align="absmiddle"></td>
<td align="center"></td>
</tr>
<tr>
<td><a href="https://github.com/TomMajor/SmartHome/tree/master/HB-TM-Devices-AddOn">HB-TM-Devices </a></td>
<td align="center">- </td>
<td align="center"><img class="emoji" title=":heavy_check_mark:" alt=":heavy_check_mark:" src="https://camo.githubusercontent.com/bf2f3b385cdfd8be9c670a2b1e7a7de8b1dd306d9f2acc3ffa0874fc2f5127b9/68747470733a2f2f6769746875622e6769746875626173736574732e636f6d2f696d616765732f69636f6e732f656d6f6a692f756e69636f64652f323731342e706e67" data-canonical-src="https://github.githubassets.com/images/icons/emoji/unicode/2714.png" width="20" height="20" align="absmiddle"></td>
<td align="center"><img class="emoji" title=":heavy_check_mark:" alt=":heavy_check_mark:" src="https://camo.githubusercontent.com/bf2f3b385cdfd8be9c670a2b1e7a7de8b1dd306d9f2acc3ffa0874fc2f5127b9/68747470733a2f2f6769746875622e6769746875626173736574732e636f6d2f696d616765732f69636f6e732f656d6f6a692f756e69636f64652f323731342e706e67" data-canonical-src="https://github.githubassets.com/images/icons/emoji/unicode/2714.png" width="20" height="20" align="absmiddle"></td>
<td align="center"></td>
</tr>
<tr>
<td><a href="https://github.com/rdmtc/RedMatic/releases/latest">RedMatic </a></td>
<td align="center">7.1.1 </td>
<td align="center"><img class="emoji" title=":heavy_check_mark:" alt=":heavy_check_mark:" src="https://camo.githubusercontent.com/bf2f3b385cdfd8be9c670a2b1e7a7de8b1dd306d9f2acc3ffa0874fc2f5127b9/68747470733a2f2f6769746875622e6769746875626173736574732e636f6d2f696d616765732f69636f6e732f656d6f6a692f756e69636f64652f323731342e706e67" data-canonical-src="https://github.githubassets.com/images/icons/emoji/unicode/2714.png" width="20" height="20" align="absmiddle"></td>
<td align="center"><img class="emoji" title=":heavy_check_mark:" alt=":heavy_check_mark:" src="https://camo.githubusercontent.com/bf2f3b385cdfd8be9c670a2b1e7a7de8b1dd306d9f2acc3ffa0874fc2f5127b9/68747470733a2f2f6769746875622e6769746875626173736574732e636f6d2f696d616765732f69636f6e732f656d6f6a692f756e69636f64652f323731342e706e67" data-canonical-src="https://github.githubassets.com/images/icons/emoji/unicode/2714.png" width="20" height="20" align="absmiddle"></td>
<td align="center">OVA/IntelNUC Kompatibel ab 3.53.34.20201121 </td>
</tr>
<tr>
<td><a href="https://github.com/hobbyquaker/ccu-addon-redis">Redis Addon </a></td>
<td align="center">3.2.11+0 </td>
<td align="center"><img class="emoji" title=":heavy_check_mark:" alt=":heavy_check_mark:" src="https://camo.githubusercontent.com/bf2f3b385cdfd8be9c670a2b1e7a7de8b1dd306d9f2acc3ffa0874fc2f5127b9/68747470733a2f2f6769746875622e6769746875626173736574732e636f6d2f696d616765732f69636f6e732f656d6f6a692f756e69636f64652f323731342e706e67" data-canonical-src="https://github.githubassets.com/images/icons/emoji/unicode/2714.png" width="20" height="20" align="absmiddle"></td>
<td align="center"><img class="emoji" title=":heavy_exclamation_mark:" alt=":heavy_exclamation_mark:" src="https://camo.githubusercontent.com/7e7aa9d49d8732005cdd4e6d7d47b02a86c711813fd261281d740b1ba6965ea7/68747470733a2f2f6769746875622e6769746875626173736574732e636f6d2f696d616765732f69636f6e732f656d6f6a692f756e69636f64652f323735372e706e67" data-canonical-src="https://github.githubassets.com/images/icons/emoji/unicode/2757.png" width="20" height="20" align="absmiddle"></td>
<td align="center"></td>
</tr>
<tr>
<td><a href="https://github.com/mdzio/ccu-jack/releases/latest">CCU Jack </a></td>
<td align="center">- </td>
<td align="center"><img class="emoji" title=":heavy_check_mark:" alt=":heavy_check_mark:" src="https://camo.githubusercontent.com/bf2f3b385cdfd8be9c670a2b1e7a7de8b1dd306d9f2acc3ffa0874fc2f5127b9/68747470733a2f2f6769746875622e6769746875626173736574732e636f6d2f696d616765732f69636f6e732f656d6f6a692f756e69636f64652f323731342e706e67" data-canonical-src="https://github.githubassets.com/images/icons/emoji/unicode/2714.png" width="20" height="20" align="absmiddle"></td>
<td align="center"><img class="emoji" title=":heavy_check_mark:" alt=":heavy_check_mark:" src="https://camo.githubusercontent.com/bf2f3b385cdfd8be9c670a2b1e7a7de8b1dd306d9f2acc3ffa0874fc2f5127b9/68747470733a2f2f6769746875622e6769746875626173736574732e636f6d2f696d616765732f69636f6e732f656d6f6a692f756e69636f64652f323731342e706e67" data-canonical-src="https://github.githubassets.com/images/icons/emoji/unicode/2714.png" width="20" height="20" align="absmiddle"></td>
<td align="center">One installation package per platform </td>
</tr>
<tr>
<td><a href="https://github.com/hobbyquaker/ccu-addon-mosquitto/releases/latest">Mosquitto </a></td>
<td align="center">1.5.8+2 </td>
<td align="center"><img class="emoji" title=":heavy_check_mark:" alt=":heavy_check_mark:" src="https://camo.githubusercontent.com/bf2f3b385cdfd8be9c670a2b1e7a7de8b1dd306d9f2acc3ffa0874fc2f5127b9/68747470733a2f2f6769746875622e6769746875626173736574732e636f6d2f696d616765732f69636f6e732f656d6f6a692f756e69636f64652f323731342e706e67" data-canonical-src="https://github.githubassets.com/images/icons/emoji/unicode/2714.png" width="20" height="20" align="absmiddle"></td>
<td align="center"><img class="emoji" title=":heavy_exclamation_mark:" alt=":heavy_exclamation_mark:" src="https://camo.githubusercontent.com/7e7aa9d49d8732005cdd4e6d7d47b02a86c711813fd261281d740b1ba6965ea7/68747470733a2f2f6769746875622e6769746875626173736574732e636f6d2f696d616765732f69636f6e732f656d6f6a692f756e69636f64652f323735372e706e67" data-canonical-src="https://github.githubassets.com/images/icons/emoji/unicode/2757.png" width="20" height="20" align="absmiddle"></td>
<td align="center"></td>
</tr>
<tr>
<td><a href="https://github.com/thkl/Homematic-Virtual-Interface">HomeMatic Virtual Interface </a></td>
<td align="center">- </td>
<td align="center"><img class="emoji" title=":heavy_check_mark:" alt=":heavy_check_mark:" src="https://camo.githubusercontent.com/bf2f3b385cdfd8be9c670a2b1e7a7de8b1dd306d9f2acc3ffa0874fc2f5127b9/68747470733a2f2f6769746875622e6769746875626173736574732e636f6d2f696d616765732f69636f6e732f656d6f6a692f756e69636f64652f323731342e706e67" data-canonical-src="https://github.githubassets.com/images/icons/emoji/unicode/2714.png" width="20" height="20" align="absmiddle"></td>
<td align="center"><img class="emoji" title=":heavy_exclamation_mark:" alt=":heavy_exclamation_mark:" src="https://camo.githubusercontent.com/7e7aa9d49d8732005cdd4e6d7d47b02a86c711813fd261281d740b1ba6965ea7/68747470733a2f2f6769746875622e6769746875626173736574732e636f6d2f696d616765732f69636f6e732f656d6f6a692f756e69636f64652f323735372e706e67" data-canonical-src="https://github.githubassets.com/images/icons/emoji/unicode/2757.png" width="20" height="20" align="absmiddle"></td>
<td align="center"></td>
</tr>
<tr>
<td><a href="https://github.com/zautrix/hm-iobroker">ioBroker Addon </a></td>
<td align="center">- </td>
<td align="center"><img class="emoji" title=":heavy_check_mark:" alt=":heavy_check_mark:" src="https://camo.githubusercontent.com/bf2f3b385cdfd8be9c670a2b1e7a7de8b1dd306d9f2acc3ffa0874fc2f5127b9/68747470733a2f2f6769746875622e6769746875626173736574732e636f6d2f696d616765732f69636f6e732f656d6f6a692f756e69636f64652f323731342e706e67" data-canonical-src="https://github.githubassets.com/images/icons/emoji/unicode/2714.png" width="20" height="20" align="absmiddle"></td>
<td align="center"><img class="emoji" title=":heavy_exclamation_mark:" alt=":heavy_exclamation_mark:" src="https://camo.githubusercontent.com/7e7aa9d49d8732005cdd4e6d7d47b02a86c711813fd261281d740b1ba6965ea7/68747470733a2f2f6769746875622e6769746875626173736574732e636f6d2f696d616765732f69636f6e732f656d6f6a692f756e69636f64652f323735372e706e67" data-canonical-src="https://github.githubassets.com/images/icons/emoji/unicode/2757.png" width="20" height="20" align="absmiddle"></td>
<td align="center"></td>
</tr>
<tr>
<td><a href="https://github.com/thkl/hap-homematic">HAP-HomeMatic </a></td>
<td align="center">0.0.11 </td>
<td align="center"><img class="emoji" title=":heavy_check_mark:" alt=":heavy_check_mark:" src="https://camo.githubusercontent.com/bf2f3b385cdfd8be9c670a2b1e7a7de8b1dd306d9f2acc3ffa0874fc2f5127b9/68747470733a2f2f6769746875622e6769746875626173736574732e636f6d2f696d616765732f69636f6e732f656d6f6a692f756e69636f64652f323731342e706e67" data-canonical-src="https://github.githubassets.com/images/icons/emoji/unicode/2714.png" width="20" height="20" align="absmiddle"></td>
<td align="center">? </td>
<td align="center"></td>
</tr>
<tr>
<td><a href="https://github.com/jens-maus/hm-watchdog">hm-watchdog </a></td>
<td align="center">- </td>
<td align="center"><img class="emoji" title=":heavy_exclamation_mark:" alt=":heavy_exclamation_mark:" src="https://camo.githubusercontent.com/7e7aa9d49d8732005cdd4e6d7d47b02a86c711813fd261281d740b1ba6965ea7/68747470733a2f2f6769746875622e6769746875626173736574732e636f6d2f696d616765732f69636f6e732f656d6f6a692f756e69636f64652f323735372e706e67" data-canonical-src="https://github.githubassets.com/images/icons/emoji/unicode/2757.png" width="20" height="20" align="absmiddle"></td>
<td align="center"><img class="emoji" title=":heavy_exclamation_mark:" alt=":heavy_exclamation_mark:" src="https://camo.githubusercontent.com/7e7aa9d49d8732005cdd4e6d7d47b02a86c711813fd261281d740b1ba6965ea7/68747470733a2f2f6769746875622e6769746875626173736574732e636f6d2f696d616765732f69636f6e732f656d6f6a692f756e69636f64652f323735372e706e67" data-canonical-src="https://github.githubassets.com/images/icons/emoji/unicode/2757.png" width="20" height="20" align="absmiddle"></td>
<td align="center">Functionality was integrated in RaspberryMatic. </td>
</tr>
</tbody>
</table>
              </div>