
## Known problems
 The following is a list of known problems or bugs and possibly also possible scenarios for how to avoid these errors or whether these have already been known / corrected.  Please note that the approaches here are experimental and should only be carried out by experienced HomeMatic / Linux users.

 * ** Bad reception / transmission quality of the radio module: **

   The antenna of the radio module sold by eQ3 / ELV for the RaspberryPi (HM-MOD-RPI-PCB, RPI-RF-MOD) tends to have a poorer reception / transmission quality than a CCU2 itself. In order to reach all HomeMatic devices in a house correctly it may be necessary to use one or more wireless gateways or an alternative antenna variant (see http://homematic-forum.de/forum/viewtopic.php?f=27&t=27287).

 * ** No RealTimeClock (RTC) in the RaspberryPi: **

   Since a RaspberryPi does not have a so-called RealTimeClock (RTC) as standard, when it starts up, the time is set to 1.1.1970 until successful synchronization with a time server (NTP server) and therefore CCU functions can only function to a limited extent.  How to put such an RTC module into operation in a RaspberryPi within RaspberryMatic is described here: http://homematic-forum.de/forum/viewtopic.php?f=56&t=27684

 * ** homematicIP devices or homematicIP teaching does not work after a CCU2 configuration restore: **

   Depending on the point in time or with which CCU2 firmware a homematicIP device was trained on a CCU2, when switching from a CCU2 to RaspberryMatic, the homematicIP device may not work under RaspberryMatic and / or the homematicIP training mode may no longer be started can be.  The reason for this is that the homematicIP device (s) with a beta firmware of the CCU2 with homematicIP support were trained and a fixed network key was used that no longer works under RaspberryMatic.  In this case, unfortunately, you have to proceed as follows and relearn all homematicIP devices freshly (including factory reset):

   1. Via SSH (as user `root`) execute the following command under RaspberryMatic:

      `` rm -rf /etc/config/hmip_*.conf / etc / config / crRFD / * ''
   2. Restart the RaspberryMatic
   3. Try to see whether the homematicIP learning mode works again after restarting
   4. All homematicIP devices are factory reset and completely relearned

 * ** Status for the firmware updates cannot be viewed: **

   The RaspberryMatic system transfers the firmware data to the devices in the background.  Since this functionality is completely in the closed source HMIPServer.jar from eQ3, RaspberryMatic cannot implement a progress indicator or the like.  Should EQ3 also release the HMIPServer.jar in the source code in the future, this case can be worked on.

 Further reported / verified problems or solutions can of course also be found in the [Issue-Tracker] (https://github.com/jens-maus/RaspberryMatic/issues).  Please also use this to report new, verified and reproducible problems.

 ## Collaboration / further development
 Since RaspberryMatic is a free, non-commercial community project, it naturally depends heavily on help and feedback from the community.  So that further development at a high level can also be guaranteed in the future, participation in the further development of RaspberryMatic should be explicitly called for, because there are  still some ideas that could be implemented.  In addition to direct further developments, you can of course (if you lack the know-how) participate in the development of RaspberryMatic in other ways:

 * ** Direct development participation: ** Please participate by means of pull requests or direct patches in the [RaspberryMatic project on GitHub] (https://github.com/jens-maus/RaspberryMatic).
 * ** Reporting of bugs / bug reports: ** Please use the [GitHub-Issue-Tracker] (https://github.com/jens-maus/RaspberryMatic/issues) of the RaspberryMatic project
 * ** Reporting extensions / feature requests: ** Please use the [GitHub-Issue-Tracker] (https://github.com/jens-maus/RaspberryMatic/issues) of the RaspberryMatic project
