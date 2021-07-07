<div class="markdown-body">
                <h2>
<a id="user-content-bekannte-probleme" class="anchor" href="#bekannte-probleme" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M7.775 3.275a.75.75 0 001.06 1.06l1.25-1.25a2 2 0 112.83 2.83l-2.5 2.5a2 2 0 01-2.83 0 .75.75 0 00-1.06 1.06 3.5 3.5 0 004.95 0l2.5-2.5a3.5 3.5 0 00-4.95-4.95l-1.25 1.25zm-4.69 9.64a2 2 0 010-2.83l2.5-2.5a2 2 0 012.83 0 .75.75 0 001.06-1.06 3.5 3.5 0 00-4.95 0l-2.5 2.5a3.5 3.5 0 004.95 4.95l1.25-1.25a.75.75 0 00-1.06-1.06l-1.25 1.25a2 2 0 01-2.83 0z"></path></svg></a>known problems </h2>
<p>In the following there is a list of known problems or bugs and, if applicable, also possible scenarios for how to work around these errors or whether these have already been known / corrected.  Please note that the approaches here are experimental and should only be carried out by experienced HomeMatic / Linux users. </p>
<ul>
<li>
<p><strong>Bad reception / transmission quality of the radio module: </strong></p>
<p>The antenna of the radio module sold by eQ3 / ELV for the RaspberryPi (HM-MOD-RPI-PCB, RPI-RF-MOD) tends to have a poorer reception / transmission quality than a CCU2 itself. In order to reach all HomeMatic devices in a house correctly it may be necessary to use one or more wireless gateways or an alternative antenna variant (see <a href="http://homematic-forum.de/forum/viewtopic.php?f=27&amp;t=27287" rel="nofollow">http://homematic-forum.de/forum/viewtopic.php?f=27&amp;t=27287 </a>). </p>
</li>
<li>
<p><strong>No RealTimeClock (RTC) in the RaspberryPi: </strong></p>
<p>Since a RaspberryPi does not have a so-called RealTimeClock (RTC) as standard, when it starts up, the time is set to 1.1.1970 until successful synchronization with a time server (NTP server) and therefore CCU functions can only function to a limited extent. How to put such an RTC module into operation in a RaspberryPi within RaspberryMatic is described here: <a href="http://homematic-forum.de/forum/viewtopic.php?f=56&amp;t=27684" rel="nofollow">http://homematic-forum.de/forum/viewtopic.php?f=56&amp;t=27684 </a></p>
</li>
<li>
<p><strong>homematicIP devices or homematicIP teaching does not work after a CCU2 configuration restore: </strong></p>
<p>Depending on the point in time or with which CCU2 firmware a homematicIP device was trained on a CCU2, when switching from a CCU2 to RaspberryMatic, the homematicIP device may not work under RaspberryMatic and / or the homematicIP training mode may no longer be started can be.  The reason for this is that the homematicIP device (s) with a beta firmware of the CCU2 with homematicIP support were trained and a fixed network key was used that no longer works under RaspberryMatic.  In this case, unfortunately, you have to proceed as follows and relearn all homematicIP devices freshly (including factory reset): </p>
<ol>
<li>
<p>Via SSH (as a user <code>root</code>) execute the following command under RaspberryMatic: </p>
<p><code>rm -rf /etc/config/hmip_*.conf /etc/config/crRFD/*</code></p>
</li>
<li>
<p>Restart RaspberryMatic </p>
</li>
<li>
<p>Try whether the homematicIP learning mode works again after the new start-up </p>
</li>
<li>
<p>All homematicIP devices are factory reset and completely retrained </p>
</li>
</ol>
</li>
<li>
<p><strong>Status for the firmware updates cannot be viewed: </strong></p>
<p>The RaspberryMatic system transfers the firmware data to the devices in the background.  Since this functionality is completely in the closed source HMIPServer.jar from eQ3, RaspberryMatic cannot implement a progress display or the like.  Should EQ3 also release the HMIPServer.jar in the source code in the future, this case can be worked on. </p>
</li>
</ul>
<p>Further reported / verified problems or solutions can of course also be found in the <a href="https://github.com/jens-maus/RaspberryMatic/issues">issue tracker </a>. Please also use this to report new, verified and reproducible problems. </p>
<h2>
<a id="user-content-mitarbeit--weiterentwicklung" class="anchor" href="#mitarbeit--weiterentwicklung" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M7.775 3.275a.75.75 0 001.06 1.06l1.25-1.25a2 2 0 112.83 2.83l-2.5 2.5a2 2 0 01-2.83 0 .75.75 0 00-1.06 1.06 3.5 3.5 0 004.95 0l2.5-2.5a3.5 3.5 0 00-4.95-4.95l-1.25 1.25zm-4.69 9.64a2 2 0 010-2.83l2.5-2.5a2 2 0 012.83 0 .75.75 0 001.06-1.06 3.5 3.5 0 00-4.95 0l-2.5 2.5a3.5 3.5 0 004.95 4.95l1.25-1.25a.75.75 0 00-1.06-1.06l-1.25 1.25a2 2 0 01-2.83 0z"></path></svg></a>Collaboration / further development </h2>
<p>Since RaspberryMatic is a free, non-commercial community project, it naturally depends heavily on help and feedback from the community.  So that further development at a high level can also be guaranteed in the future, participation in the further development of RaspberryMatic should be explicitly called for, because there are  still some ideas that could be implemented.  In addition to direct further developments, you can of course (if you lack the know-how) participate in the development of RaspberryMatic in other ways: </p>
<ul>
<li>
<strong>Direct development participation: </strong>Please in the by means of pull requests or direct patches <a href="https://github.com/jens-maus/RaspberryMatic">RaspberryMatic project on GitHub </a>participate . </li>
<li>
<strong>Reporting errors / bug reports: </strong>Please use the <a href="https://github.com/jens-maus/RaspberryMatic/issues">GitHub issue tracker of </a>the RaspberryMatic project </li>
<li>
<strong>Reporting extensions / feature requests: </strong>Please use the <a href="https://github.com/jens-maus/RaspberryMatic/issues">GitHub issue tracker of </a>the RaspberryMatic project </li>
</ul>
              </div>