> [!NOTE]
> Pages marked with _(DE)_ are currently only available in German.

## Known Issues

The following lists known issues (bugs, limitations) together with possible workarounds. **Please note:** some of the suggested measures are aimed at **experienced HomeMatic/Linux users**. Changes are made at your own risk; always create a [backup](en.Administration#backup--restore) beforehand.

### 1) Low Transmit/Receive Performance of the Radio Module

The range of radio modules plugged directly onto a single-board computer (`RPI-RF-MOD`, `HM-MOD-RPI-PCB`) may be lower than expected depending on the installation situation. Whether communication is affected by radio interference can be seen with the `RPI-RF-MOD` or `HmIP-RFUSB` from the [carrier sense value](en.FAQ#carrier-sense) on the WebUI start page. Possible remedies:

* Place the radio module **remotely** and as centrally as possible in the building using an adapter board (`HB-RF-USB-2`, `HB-RF-ETH`).
* Use additional **radio gateways** or access points (e.g. HM-LGW for HomeMatic, [HmIP-HAP](Tipps#homematicip-accesspoint-hmip-hap-als-hmip-gateway) _(DE)_ for Homematic IP).
* On a **Raspberry Pi 4**, devices connected to the **USB 3 ports** (e.g. USB SSDs) can considerably interfere with the radio reception of a GPIO radio module. OpenCCU detects this constellation and warns with the alarm message `WatchDog: rpi4-usb3`. In this case, connect the USB devices to a USB 2 port or operate the radio module remotely using an adapter board.

### 2) Homematic IP Devices Unreachable after Restart/Power Failure

If OpenCCU starts without a valid system time – e.g. after a power failure when no real-time clock (RTC) is available and the router or NTP time source is not yet reachable – some or all Homematic IP devices may no longer communicate with the central unit afterwards (communication error), while HomeMatic devices continue to work. The cause is the handling of the Homematic IP security counter in the Homematic IP service of eQ-3 (see [issue #4274](https://github.com/OpenCCU/OpenCCU/issues/4274)).

**Prevention:**
* Ensure a valid system time right at startup: the `RPI-RF-MOD` has a built-in RTC; with other radio modules, use an [RTC module](en.Introduction#improved-hardware-integration) or make sure that an NTP time source is reachable at startup.
* Starting with the next OpenCCU version (after 3.89.11.20260919), OpenCCU additionally restores the last known system time at startup if neither an RTC nor an NTP time source is available.

**Devices already affected:** These can usually be put back into operation by briefly disconnecting them from power (e.g. removing the battery) and – if that does not help – by resetting them to factory settings and pairing them again.

### 3) No Progress Visible for Device Firmware Updates

OpenCCU transfers firmware to Homematic IP devices **in the background**. The related processes are entirely handled by the Homematic IP service (`HMIPServer`) of eQ-3, which is only provided as a binary. OpenCCU can therefore **not** provide a more detailed progress indication.

---

Further reported issues and possible solutions can be found in the **[issue tracker](https://github.com/OpenCCU/OpenCCU/issues)** and in the [frequently asked questions (FAQ)](en.FAQ).

## Request Help

For questions or problems regarding OpenCCU, please proceed as follows:

1. First check this **documentation** and the **[frequently asked questions (FAQ)](en.FAQ)**.
2. Search the **[GitHub Discussions](https://github.com/OpenCCU/OpenCCU/discussions)** (English) or the **[OpenCCU subforum](https://homematic-forum.de/forum/viewforum.php?f=65)** of the HomeMatic forum (German) for existing answers. The vast majority of topics have already been discussed there.
3. If no solution can be found, post a **new request** there.

The [issue tracker](https://github.com/OpenCCU/OpenCCU/issues) on GitHub is used exclusively for development and is **not** a support channel. General help requests will not be answered there.

To get help quickly, a request should contain the following information:

* the **OpenCCU version** used (see **Settings → Control panel → CCU maintenance**),
* the **platform** (e.g. Raspberry Pi 5, Proxmox VE, Docker, Home Assistant app),
* the **radio module** or adapter board used (e.g. `RPI-RF-MOD`, `HmIP-RFUSB`, `HB-RF-ETH`),
* a description of the problem that is as precise as possible, including the steps that led to it,
* relevant excerpts from the **log files** (**Settings → Control panel → CCU maintenance → Download log file**, see also [Log Data and Log Level](WebUI-Benutzung#log-daten-und-log-level) _(DE)_).

## FAQ

Answers to frequently asked questions can be found on the page **[FAQ – Frequently Asked Questions](en.FAQ)**.

## Bug Reports

Bugs in OpenCCU – including bugs in the CCU components originating from eQ-3 (e.g. ReGaHss, HMIPServer, rfd) – are reported in the **[OpenCCU issue tracker](https://github.com/OpenCCU/OpenCCU/issues)**. Please note the following:

1. First discuss the problem in the [GitHub Discussions](https://github.com/OpenCCU/OpenCCU/discussions) or the [OpenCCU subforum](https://homematic-forum.de/forum/viewforum.php?f=65) until it is clear that it is actually a bug in OpenCCU.
2. Check whether the bug has already been reported in the [issue tracker](https://github.com/OpenCCU/OpenCCU/issues) and, if necessary, reproduce it with the **latest OpenCCU version**.
3. Create a new issue using the **"Bug Report"** template and fill in all fields as completely as possible: description of the bug and the expected behavior, steps to reproduce, OpenCCU version, platform, radio module and relevant log excerpts.

Incomplete or non-reproducible bug reports may be closed – please do not take this personally. If something is still missing, an issue can be reopened at any time.

> [!IMPORTANT]
> Please report **security vulnerabilities** in accordance with the [security policy](https://github.com/OpenCCU/OpenCCU/blob/master/SECURITY.md) and describe as precisely as possible how the problem can be reproduced. Security fixes are only provided for the latest version.

## Feature Requests

Requests for new features or improvements are welcome:

1. First present and discuss the request in the [GitHub Discussions](https://github.com/OpenCCU/OpenCCU/discussions) or the [OpenCCU subforum](https://homematic-forum.de/forum/viewforum.php?f=65).
2. Then create a new issue using the **"Feature Request"** template in the [issue tracker](https://github.com/OpenCCU/OpenCCU/issues) and describe the underlying problem, the desired solution and any alternatives considered.

## Contributions & Development

OpenCCU is a **free, non-commercial community project** and thrives on **feedback** and **contributions** from its users. Everyone can help in various ways:

* **Help in the forum:** Answer questions of other users in the [GitHub Discussions](https://github.com/OpenCCU/OpenCCU/discussions) or the [OpenCCU subforum](https://homematic-forum.de/forum/viewforum.php?f=65).
* **Documentation:** This wiki can be edited directly by **any** logged-in GitHub user (**Edit** button on every page). Corrections, additions and especially **translations** of the German pages into English are very welcome. The German pages serve as the content reference.
* **Report bugs and suggest features:** see [Bug Reports](#bug-reports) and [Feature Requests](#feature-requests).
* **Development:** Code contributions are welcome via **pull request** in the [OpenCCU repository](https://github.com/OpenCCU/OpenCCU). The following applies:
  1. First create an issue (if not already existing) describing the problem and the planned approach.
  2. Fork the repository into your own GitHub account and implement the changes there.
  3. Ideally squash the changes into **one** commit with a meaningful description and submit the pull request referencing the issue.
  4. By submitting, you accept that the contribution is published under the **Apache 2.0 license** (see [CONTRIBUTING.md](https://github.com/OpenCCU/OpenCCU/blob/master/CONTRIBUTING.md)).

  How to build OpenCCU yourself is described in [DEVELOPMENT.md](https://github.com/OpenCCU/OpenCCU/blob/master/DEVELOPMENT.md). The [Code of Conduct](https://github.com/OpenCCU/OpenCCU/blob/master/CODE_OF_CONDUCT.md) applies to all interactions with the project.

### Supporting the Project

If you would like to support the further development of OpenCCU financially as well, you can do so via a [PayPal donation](https://www.paypal.com/cgi-bin/webscr?cmd=_s-xclick&hosted_button_id=RAQSDY9YNZVCL) or via [GitHub Sponsors](https://github.com/sponsors/OpenCCU).

Thank you very much for any support – every bit of feedback helps to improve OpenCCU further.
