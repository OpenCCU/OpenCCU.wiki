Below you will find practical tips around OpenCCU – from gateway specifics and program tricks to system options.

---

## homematicIP AccessPoint (HmIP-HAP) as HmIP Gateway

The **HmIP-HAP** can be used with OpenCCU as a **gateway for extending the range** of **Homematic IP** devices (Homematic IP only; for classic HomeMatic, BidCos-RF LAN gateways are still required). For this purpose, the HAP is paired directly with OpenCCU like **any other Homematic IP device**. Afterwards, further Homematic IP devices can be added that communicate via the HAP.

> **Important:** Operating an HmIP-HAP with OpenCCU requires an **`RPI-RF-MOD`** **or** an **`HmIP-RFUSB`**. An **`HM-MOD-RPI-PCB`** or other older radio modules are **not compatible**.

The same applies to the Homematic IP Wired Access Point **`HmIPW-DRAP`**. If OpenCCU is run as a **Home Assistant app**, the [OpenCCU HAP/DRAP-Helper](en.Installation-HomeAssistant#hmip-haphmipw-drap-support) app is additionally required for an `HmIP-HAP` or `HmIPW-DRAP`.

### Troubleshooting (Pairing / Firmware Update)

- With an active **OpenCCU firewall**, open **port 9293**.
- Directly after starting a firmware update, block the **internet access** of the HAP in the router for testing, so that no cloud update interferes (may prevent a flashing red LED).
- Assign a **fixed IP address** to the HAP (router DHCP reservation or **eQ-3 NetFinder**).
- **IGMP snooping** in switches can interfere with multicast traffic; if problems occur, **disable** snooping. Avoid **DLAN/powerline** if possible.
- If the HAP does not appear in the inbox: **restart** OpenCCU **1–2 times**.

---

## Negated Conditions in Programs

Since version 3.53.x, conditions in programs can be **negated**. A program then **only triggers** if the specified condition is **not** true.

For this purpose, there is an additional drop-down field between **system variable/device** and **state**:

![rm_negation1](https://user-images.githubusercontent.com/2418128/94142031-ea0f8f00-fe6d-11ea-8b46-101abc98b3b5.png)

The default is **empty**; select **"not"** to negate the condition:

![rm_negation2](https://user-images.githubusercontent.com/2418128/94142032-eb40bc00-fe6d-11ea-9cd5-5adf26a37ae5.png)

**Example – window not closed (window handle sensor):**

_Conventional:_
```text
If:
  Device "My window handle" at "Tilted"  "Trigger on change"
OR
  Device "My window handle" at "Open"    "Trigger on change"
Then:
  ...
```

_With negation:_
```text
If:
  Device "My window handle" "Not" at "Closed"  "Trigger on change"
Then:
  ...
```

This also makes it easy to express "everything except …" for **value list system variables** – as well as for **string system variables**.

See also: [HomeMatic forum](https://homematic-forum.de/forum/viewtopic.php?f=65&t=58295) (German).

---

## Time Module with Extended Astro Function (Offset and Limit)

Since version 3.51.x, the astro function supports **offsets** and **limits**. This allows a program, for example, to trigger **30 minutes before sunrise** and to let the condition become **false** again **30 minutes after sunrise**.

**Example:**

![tipps_astro_offset](https://user-images.githubusercontent.com/2418128/94141286-cc8df580-fe6c-11ea-88dc-526144cab0a9.png)

If you leave the value after **"or for"** empty, the condition remains valid as before until the **next** change of **sunrise/sunset**.

---

## Disabling the Internet Connection Monitoring

By default, OpenCCU regularly checks the internet connection and reports with the alarm message **`WatchDog: no-internet`** if the internet connection fails for a longer period of time (see also [FAQ](en.FAQ#why-does-openccu-access-googlecom)). If OpenCCU is deliberately operated without internet access, this monitoring can conveniently be disabled in the WebUI under **Settings → Control panel → Advanced settings → Internet Monitoring**. Alternatively, this is also possible via the **command line** or a **ReGa script**.

> **Note:** **Pairing Homematic IP** devices requires a **working internet connection** (key exchange with eQ-3 servers). Keys are also **renewed** online when **changing the radio module**.

### Variant 1 – via SSH

```sh
# Disable monitoring
touch /etc/config/internetCheckDisabled

# Re-enable monitoring
rm -f /etc/config/internetCheckDisabled
monit monitor internetCheck
```

### Variant 2 – via ReGa script (WebUI → Test script)

```c++
! Disable
system.Exec("touch /etc/config/internetCheckDisabled");
```

```c++
! Enable
system.Exec("rm -f /etc/config/internetCheckDisabled; monit monitor internetCheck");
```
