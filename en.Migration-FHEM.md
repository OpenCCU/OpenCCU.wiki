Many users already run a smart home system and want to switch to **OpenCCU** (or use OpenCCU as an app in **Home Assistant**). Tutorials and videos often state that **Homematic devices** have to be **unpaired** from the old central unit or even **reset to factory settings** for this. This is not strictly necessary: with some effort, **Homematic devices (classic, not Homematic IP)** can be **taken over** to OpenCCU, and **parallel operation** of OpenCCU and the previous system is basically possible.

> **Note:** This guide describes the migration **from FHEM** to **OpenCCU** as an example. **AES encryption** is not covered. The steps require **basic Linux knowledge** (SSH access, navigating the file system, editing files e.g. with `vi`).

## Basics

Every device controlled by a central unit is **paired** with it. The basis for this is the so-called **HM-ID** (also **BidCos address**). OpenCCU currently offers **no** way to change the HM-ID via the WebUI; this is only possible at **operating system level**.

## Reusing the HM-MOD-RPI-PCB

Under FHEM, an **HM-MOD-RPI-PCB** on a **Raspberry Pi** is frequently used. This setup can still be used:

- run OpenCCU **directly** on the Raspberry Pi (as a standalone central unit), **or**
- configure the Raspberry Pi as a **LAN gateway** and integrate it into the actual central unit (e.g. OpenCCU as a **Home Assistant app**).

Solutions that combine an HM-MOD-RPI-PCB with an **ESP8266** (e.g. Wemos D1 mini as a WiFi Homematic interface) are **not supported**. If you want a similarly compact setup, use a **Raspberry Pi Zero 2 W** (image `rpi3`) with an HM-MOD-RPI-PCB. The original Raspberry Pi Zero (W) is no longer supported by OpenCCU, since OpenCCU is only available as a 64-bit system.

## Setup

Install OpenCCU as described in the documentation. If OpenCCU is operated with a **LAN gateway**, it should already be connected to the central unit. **SSH** must be enabled on the **central unit** and (if present) the **gateway** (WebUI: **Settings → Control panel → Security → SSH**). Access is done with the user **`root`** and the **SSH password that has been set**.

## Changing the HM-ID

After the first start, OpenCCU adopts the HM-ID of the **first connected Homematic interface**. Even if a different interface is used later, this HM-ID is retained. Changing it **only in the LAN gateway** is **not** sufficient. The HM-ID must be changed **in the central unit** and – if used – **in the LAN gateway**.

> **Procedure:** It is best to start **only one** OpenCCU instance at a time and change the HM-ID on **this** device, so that there is **no mutual exchange** of the HM-ID between central unit and gateway.

The HM-ID is stored in the file **`ids`**. This file exists **in two places**:

- `/var/ids`
- `/etc/config/ids`

In the file, the HM-ID is called **`BidCos-Address`**. **Both files** must be adjusted **both** in the **OpenCCU central unit** and in the **OpenCCU LAN gateway**.

> **Note the format:** It may happen that the HM-ID is stored **decimally** in the central unit (instead of **hexadecimally**). In this case, convert the **hex value** to **decimal** and enter it that way.  
> Example: `0x123ABC` → `1194684`

Once the HM-IDs in the **central unit** and the **LAN gateway** have been updated, **restart both devices**. After booting, the central unit should show the gateway as **connected** again.

## OpenCCU as a Home Assistant App

If OpenCCU is run as an **app** in Home Assistant, the SSH port of the app is not exposed by default. To be able to change the HM-ID via SSH as described above:

1. In Home Assistant under **Settings → Apps → OpenCCU**, in the **Network** section of the **Configuration** tab, assign a free host port (e.g. `2222`) to the container port **`22/tcp`** and restart the app.
2. In the OpenCCU WebUI under **Settings → Control panel → Security**, **enable SSH** and set an SSH password.
3. Connect via SSH as user **`root`** to the assigned port (e.g. `ssh -p 2222 root@<HA-IP-address>`) and change the HM-ID as described above.
4. After completing the migration, remove the port assignment again or disable SSH again.

**Alternative without exposing SSH:**

1. Create a **backup** in the OpenCCU app.
2. **Restore** the backup on a **separate OpenCCU installation** (e.g. Raspberry Pi with OpenCCU).
3. **Change** the HM-ID **there** via SSH as described above.
4. Then create a **new backup** and **restore** it in the **OpenCCU app** again.

## Pairing Devices

Once all steps have been completed, OpenCCU transmits with the **desired HM-ID**. If FHEM is still running in parallel, you can test this by pairing a Homematic device with OpenCCU **via serial number**. A message like the following then appears in the FHEM log:

```
2025.01.01 10:00:00 CUL_HM _HM-Devicename_ attack::01123ABC…
```

The hex code contains the **new HM-ID**; FHEM thereby detects that **another central unit** is accessing a device already paired in FHEM. If the HM-ID matches the one of FHEM, the device paired in OpenCCU may even appear in the **inbox**. For **clean pairing** in OpenCCU, the Homematic interface of FHEM should be **temporarily disabled** to avoid interference.

For pairing, it is recommended to take the **serial number** of the device from FHEM and use the **pairing function via serial number** in OpenCCU. Since the devices are already connected to FHEM, no action is required on most **mains-powered devices** (e.g. **shutter actuators**, **flush-mounted relays**). **Battery-powered devices** (e.g. **radiator or wall thermostats**) only report periodically; **window contacts** transmit on a state change. Here, press the **pairing button** so that the devices respond to OpenCCU promptly.

Once all desired devices have been paired in OpenCCU, their **configuration** (e.g. heating programs, shutter running times) is **taken over** and can be viewed and adjusted in OpenCCU.

Afterwards, FHEM can be **re-enabled in parallel**. The devices can then be controlled **both via FHEM and via OpenCCU**. However, this should **only be used temporarily**, as it can lead to undesired effects.
