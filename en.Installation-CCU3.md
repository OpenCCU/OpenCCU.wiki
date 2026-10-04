<img src="images/ccu3/ccu3-schritt0.png" width="250px" align="right">

To set up OpenCCU on the [CCU3 complete hardware](https://de.elv.com/smart-home-zentrale-ccu3-inklusive-aio-creator-neo-lizenz-ccu-plugin-151965) sold by eQ-3/ELV, proceed as follows. Technically, the CCU3 is based on a Raspberry Pi 3 with an `RPI-RF-MOD` radio module, so OpenCCU can be installed directly as a firmware upgrade – including the transfer of the existing configuration.

## Requirements

* A CCU3 with the **latest original CCU3 firmware**. The **base version** (3.x.y) of the original CCU3 firmware currently used must be **lower than or equal to** the OpenCCU version (3.x.y.YYYYMMDD) you want to switch to. Otherwise, the created **CCU3 backup** may **not** be importable under OpenCCU. Therefore, first update the CCU3 to the **latest CCU3 firmware** before switching.
* The choice of the [release variant](en.Introduction#release-variants): regular **OpenCCU** (approximately monthly updates) or **OpenCCU-LTS** (2–3 updates per year with more conservative changes).

## Installation

1. **Log in to the CCU3**: Log in to the **WebUI** of the CCU3.
   ![](images/ccu3/ccu3-schritt1.png)
2. **Create a system backup**: Create a **current system backup** of your CCU3. In the WebUI, click **"Create backup"** under `Settings → Control panel → Security` and wait until the `*.sbk` file has been downloaded.
   ![](images/ccu3/ccu3-schritt2.png)
3. **Download the latest OpenCCU version**: Download the latest OpenCCU version as the **`OpenCCU-3.x.y.YYYYMMDD-ccu3.tgz`** archive from **[Releases](https://github.com/OpenCCU/OpenCCU/releases/latest)** – or, for OpenCCU-LTS, the **`OpenCCU-LTS-3.x.y.YYYYMMDD-ccu3.tgz`** archive from **[OpenCCU-LTS Releases](https://github.com/homematicip/OpenCCU-LTS/releases/latest)**.
   ![](images/ccu3/ccu3-schritt3.gif)
4. **Upload the OpenCCU upgrade**: In the WebUI under `Settings → Control panel → CCU maintenance`, select the downloaded **`*.tgz` file** like a **normal firmware update** via **"Choose File"** and then transfer it via **"Upload"**. **Note:** Do **not extract** the archive.
   ![](images/ccu3/ccu3-schritt4.png)
5. **Accept the license terms**: After the upload, accept the displayed **license terms (EULA)** and confirm the upgrade.
   ![](images/ccu3/ccu3-schritt5.png)
6. **Wait for the firmware update**: The CCU3 restarts automatically and indicates the running upgrade with a **flashing magenta LED**. **Warning:** Do **not** disconnect the CCU3 from power during this phase and wait for the process to **complete**! Depending on the system, this can take **from a few minutes up to one hour**.
7. **CCU3 starts into OpenCCU**: The CCU3 then restarts again; the **yellow LED** lights up and indicates the **normal startup** (see [Status LED Function](en.Administration#rpi-rf-mod--led-status-codes)).
8. **Log in to the OpenCCU WebUI**: Use your web browser to connect to the WebUI again. The **OpenCCU logo** should now be visible in the upper left corner – this confirms the successful installation. The previous configuration including installed CCU add-ons has been transferred automatically.
   ![](images/ccu3/ccu3-schritt8.png)

Afterwards, the [first steps after installation](en.Installation#first-steps-after-installation) help with the further setup.

## Updates

The `*-ccu3.tgz` archive is **only required for the initial migration** from the original CCU3 firmware. All later updates are performed as usual via the [update function of the WebUI](en.Administration#firmware-updateupgrade) or manually with the `*-rpi3.zip` archive (for OpenCCU-LTS: `OpenCCU-LTS-*-rpi3.zip`).

## Uninstallation

If you want to return to the **official CCU3 firmware**, please follow the section **[Uninstallation](Deinstallation#ccu3-hardware)** _(DE)_.
