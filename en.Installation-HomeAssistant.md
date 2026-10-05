<img src="images/ha/ha-addon-step0.png" width="400px" align="right">

**OpenCCU** can be installed as an **app** within **[Home Assistant](https://www.home-assistant.io/)**. In this mode, OpenCCU runs as a lightweight, container-based virtual appliance within **Home Assistant OS**. Home Assistant OS itself can run on various systems – from a **Raspberry Pi** to a **generic x86_64 system** or a virtual machine under **Proxmox VE** or similar virtualization environments.

As a Home Assistant app, the full CCU functionality is embedded directly into **Home Assistant** and runs alongside other integrations (e.g. **Philips Hue**, **Sonos**). In addition, OpenCCU benefits from features such as the **backups** of Home Assistant.

The following apps are available in the "**OpenCCU Apps**" repository:

| App | Purpose |
| --- | --- |
| **OpenCCU** | The regular OpenCCU central unit as a Home Assistant app. |
| **OpenCCU (snapshot)** | Experimental development version (nightly snapshot) – for testing purposes only. |
| **OpenCCU HAP/DRAP-Helper** | Helper app that assigns a dedicated IP address in the local network to the OpenCCU app, so that `HmIP-HAP` or `HmIPW-DRAP` can be used (see [below](#hmip-haphmipw-drap-support)). |
| **OpenCCU (Proxy)** | Does not provide a central unit of its own, but integrates the WebUI of an **externally** running OpenCCU into the Home Assistant sidebar (see [below](#openccu-proxy-app)). |

> [!NOTE]
> If OpenCCU is already running on separate hardware or in a VM (e.g. under **Proxmox VE**) and you only want the Homematic/Homematic IP devices to appear in Home Assistant, the **[Home Assistant integration](en.HomeAssistant-Integration)** is sufficient. In addition, the **OpenCCU (Proxy)** app can be used to open the OpenCCU WebUI within Home Assistant.

> [!IMPORTANT]
> Since Home Assistant apps (due to the underlying container technology) cannot route **multicast UDP** traffic between networks, the regular OpenCCU app **cannot** pair or use an **`HmIPW-DRAP`** (Homematic IP Wired) or an **`HmIP-HAP`** (as a Homematic IP range extender), since these devices rely on multicast UDP communication. If connecting an `HmIP-HAP`/`HmIPW-DRAP` is mandatory, the **[OpenCCU HAP/DRAP-Helper](#hmip-haphmipw-drap-support)** app must be used additionally.

---

## Requirements

1. **Home Assistant OS version 17 or newer**
   The OpenCCU app requires **Home Assistant OS 17** or newer; when using an **`HmIP-RFUSB-TK`**, at least **Home Assistant OS 17.1**. Only **aarch64** and **amd64** systems are supported. Downloads: <https://github.com/home-assistant/operating-system/releases>

2. **Enable GPIO support (only for GPIO radio modules)**
   Only required if an **`RPI-RF-MOD`** or **`HM-MOD-RPI-PCB`** is to be used on the GPIO interface. **Not required** when using **`HB-RF-USB`**, **`HB-RF-USB-2`**, **`HB-RF-ETH`**, **`HmIP-RFUSB`** or **`HmIP-RFUSB-TK`**.
   - Get access to the **boot partition** (`/mnt/boot`):
     *Mount the SD card/SSD on a PC, use* **[SSH to the host](https://developers.home-assistant.io/docs/operating-system/debugging/#ssh-access-to-the-host)**, *or attach a monitor and keyboard for a console login*.
   - **Raspberry Pi** – in `/mnt/boot/config.txt`, **uncomment** the following lines:
     ```ini
     # Enable GPIO support for RPI-RF-MOD/HM-MOD-RPI-PCB
     enable_uart=1
     dtparam=i2c_arm=on
     dtoverlay=miniuart-bt
     dtoverlay=rpi-rf-mod
     ```
   - **Tinker Board / ODROID** – in `/mnt/boot/haos-config.txt`, **uncomment**:
     ```ini
     # Enable GPIO support for RPI-RF-MOD/HM-MOD-RPI-PCB
     overlays=rpi-rf-mod
     ```
   - **Restart the Home Assistant OS host** for the changes to take effect.

---

## App Installation

> [!IMPORTANT]
> If you already run a virtualization environment such as Proxmox VE with **Home Assistant OS** as a VM, it is recommended to install OpenCCU as a separate virtual machine rather than as an app within Home Assistant. Running OpenCCU as a Home Assistant app comes with limitations and additional administrative overhead. In this case, [install OpenCCU as a separate VM](en.Installation#basic-installation-virtual) and then connect it to Home Assistant via the [**Homematic(IP) Local for OpenCCU** integration](en.HomeAssistant-Integration).

1. **Open the app store**
   In the Home Assistant user interface (`http://homeassistant.local:8123/`), open the **app store** under **Settings → Apps** (in older Home Assistant versions: **Add-ons**) and select **Repositories** via the **⋮** menu (top right).
   ![](images/ha/ha-addon-step1.png)

2. **Add the OpenCCU repository**
   Add the following URL as an additional repository:
   `https://github.com/OpenCCU/OpenCCU`
   ![](images/ha/ha-addon-step2.png)

3. **Select the OpenCCU app**
   Close the dialog, scroll to the **"OpenCCU Apps"** section and select the **"OpenCCU"** app.
   ![](images/ha/ha-addon-step3.png)

4. **Install the app**
   Click **Install** to install the OpenCCU app.
   ![](images/ha/ha-addon-step4.png)

5. **Show in sidebar & start**
   After the installation, enable **Show in sidebar** for quick access to the CCU WebUI, then click **Start**. The startup can be followed in the **Log** tab (hostname, CPU/RAM usage).
   ![](images/ha/ha-addon-step5.png)

6. **Expose additional ports (optional)**
   To make the programming interfaces of the CCU (e.g. XML-RPC, script API) reachable from other systems, configure the desired ports in the **Configuration** tab of the app.
   ![](images/ha/ha-addon-step6.png)

7. **Open the CCU WebUI**
   Click the new **OpenCCU** entry in the Home Assistant sidebar to open the familiar CCU WebUI.
   ![](images/ha/ha-addon-step7.png)

Once the app is running, you can import an existing configuration, pair devices (depending on your radio/wired hardware) and use OpenCCU just as on dedicated hardware. Afterwards, the [first steps after installation](en.Installation#first-steps-after-installation) help with the further setup.

### Updates

The OpenCCU app is updated like any other Home Assistant app via the Home Assistant user interface. Returning to an older version is only possible via a previously created Home Assistant backup of the app.

---

## Home Assistant Integration Setup

To make the Homematic/Homematic IP devices available as **entities in Home Assistant**, add the integration after the app has been set up. The step-by-step guide can be found under **[Home Assistant Integration](en.HomeAssistant-Integration)**.

---

## HmIP-HAP/HmIPW-DRAP Support

Due to the network limitations of Home Assistant apps, the regular OpenCCU app **cannot** communicate with an **`HmIP-HAP`** as a range extender or an **`HmIPW-DRAP`** as a Homematic IP Wired access point. If support for these devices is required, the **OpenCCU HAP/DRAP-Helper** app is available and is installed alongside the regular OpenCCU app. As long as it is running, it ensures that the container of the OpenCCU app gets a dedicated IPv4 address in the local network and that the routing tables are set up so that communication with an `HmIP-HAP` or `HmIPW-DRAP` is possible.

Setup of the **OpenCCU HAP/DRAP-Helper** app:

1. Install and start the regular **OpenCCU** app (see [App Installation](#app-installation)).
2. Additionally install the **OpenCCU HAP/DRAP-Helper** app from the same repository.
3. In the configuration of the helper app, set the **OpenCCU IP** option (`openccu_ip`) to a free, static IPv4 address of the local network.
4. Disable the **Protection mode** of the helper app.
5. Enable **Start on boot** as well as the **Watchdog** of the helper app so that it is started or restarted automatically.
6. Start the **OpenCCU HAP/DRAP-Helper** app and keep it running.
7. (Re)start the regular **OpenCCU app** and check in the log of the helper app whether the IPv4 address has been assigned correctly.
8. Open the WebUI of the OpenCCU app via the configured IPv4 address (e.g. `http://<IP-ADDRESS>/`) and adjust the **firewall** of OpenCCU if necessary. Note: the port settings of the OpenCCU app no longer apply, since the app is now connected **directly** to the local network via the configured IPv4 address.

Further optional settings of the helper app:

| Option | Description |
| --- | --- |
| `openccu_mac` | Fixed MAC address for the network interface of the OpenCCU app. If not set, an existing MAC address is reused or one is derived automatically. |
| `check_interval` | Interval in seconds (10–3600) for the periodic check of the network setup (default: 15). |
| `openccu_slug` | Slug of the OpenCCU app if different from the default `openccu` (e.g. `openccu-dev` for the snapshot app). |
| `network_name` | Name of the macvlan network used (default: `ccu`). |
| `parent_interface` | Network interface of the host for the macvlan network (e.g. `enp0s18`); detected automatically if not set. |
| `subnet` / `gateway` | Subnet or gateway of the macvlan network; detected automatically if not set. |

Afterwards, the OpenCCU app should be able to communicate with the paired `HmIP-HAP` or `HmIPW-DRAP` devices.

---

## OpenCCU (Proxy) App

The **OpenCCU (Proxy)** app does **not** provide a central unit of its own. It merely adds an OpenCCU entry to the Home Assistant sidebar, via which the WebUI of an **externally** running OpenCCU (e.g. on a Raspberry Pi or in a VM) can be opened within Home Assistant.

1. Install the **OpenCCU (Proxy)** app from the "OpenCCU Apps" repository.
2. In the configuration of the app, set the **`webui-url`** option to the address of the external OpenCCU WebUI (e.g. `http://192.168.178.43`; default: `http://openccu`).
3. Make sure that Home Assistant can access the WebUI of the external OpenCCU directly; if necessary, allow the IP address of the Home Assistant system in the **firewall** of OpenCCU.
4. Start the app and enable **Show in sidebar**.

---

## Uninstallation

The OpenCCU app is removed via the Home Assistant user interface (app page → **Uninstall**). A backup of the OpenCCU configuration should be created beforehand (see [Backup/Restore](en.Administration#backup--restore)).

---

## Additional Resources

Further help with installing the app:
- **YouTube (🇩🇪)** – "RaspberryMatic AddOn auf Home Assistant installieren und einrichten 2022" from the channel **simon42** (German, still under the former name RaspberryMatic)
  [![RaspberryMatic AddOn on Home Assistant](https://img.youtube.com/vi/6HNJyGrAEmQ/mqdefault.jpg)](https://www.youtube.com/watch?v=6HNJyGrAEmQ)
