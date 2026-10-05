The structure and operation of the OpenCCU WebUI largely correspond to the WebUI of the original CCU3. The following describes some functions that OpenCCU provides in addition or that are particularly relevant for operating OpenCCU.

## Log Data and Log Level

Messages and events at device level (e.g. cyclic status messages of actuators/sensors) can be found here:

- **Status and control → System protocol**
  There you can **refresh** and **delete** entries and **download** the data via the browser. To a certain extent, the generated status messages can be limited via the **device configuration**.

Further log functions can be found under:

- **Settings → Control panel → CCU maintenance → Error log**
  Here, the **log level** can be set separately for the components Homematic IP (HMIPServer), BidCos-RF, BidCos-Wired, the CCU control and the logic tier (ReGaHss). In addition, a computer to which OpenCCU forwards its log messages via **syslog** can be specified under **Syslog server address** (appropriate software must be installed on that computer). Via **Download log file**, the current log messages can be downloaded as a text file for diagnostic purposes, e.g. for a [help request](en.Support#request-help).

A third source of log data and possibly own log settings depends on the installed additional software:

- **Settings → Control panel → Additional software**
  For details and configuration options, please refer to the **documentation of the respective add-on**.

---

## Advanced Settings

Under **Settings → Control panel → Advanced settings**, various OpenCCU-specific functions that do not exist on the original CCU3 can be enabled or disabled. A help text is additionally shown in the WebUI for each option.

**WatchDog Options**

| Option | Description |
| --- | --- |
| Internet Monitoring | The internet connection is checked regularly and a WebUI alarm message is generated in case of a failure (see [Tips](en.Tips#disabling-the-internet-connection-monitoring)). |
| USB3 Monitoring (RaspberryPi4) | Warns via a WebUI alarm message if a USB 3 port of a Raspberry Pi 4 is used at the same time as a GPIO radio module, since this can cause strong radio interference. |

**System Options**

| Option | Description |
| --- | --- |
| System name | Name of the system, which is shown in the title bar or the tabs of the browser as well as on the start page. |
| Auto Backups | Automatically creates a backup every night at 00:07 (see [Automatic Backup](en.Administration#automatic-backup-cronbackup)). |
| Backup Storage Path | Storage location of the automatic backups (default: connected USB medium). |
| Backup Quantity (max.) | Maximum number of backups to keep (default: 30; with 0, no old backups are deleted). |
| Duty-Cycle system variables | Automatically creates system variables with the duty cycle values of all radio modules or gateways and updates them regularly (see [Duty Cycle](en.FAQ#duty-cycle)). |
| LED use (RF module) | Uses the LED of an `RPI-RF-MOD` or a LAN gateway to indicate alarm and service messages. |
| LED use (Onboard) | Uses the LEDs of the system board (e.g. Raspberry Pi) to indicate the system status (see [Status LED Function](en.Administration#status-led-function)). |
| Security check (Portforwarding) | Checks every Sunday at 04:00 whether OpenCCU is reachable from the internet via port forwarding and generates an alarm message if so (see [Security Advice](en.Administration#security-advice)). Not in the LXC container. |
| Protect from external internet access | Blocks access to the WebUI and programming interfaces from the internet via the firewall. **Should always remain enabled.** |
| Check for additional software updates (ccu-addons) | Checks once a day whether new versions are available for installed CCU add-ons and shows them on the start page. |
| Storage check (Bad Blocks) | Checks the system storage for defective blocks every night at 01:59 and generates an alarm message in case of errors. Not in containers (Docker/OCI, Kubernetes, Home Assistant app, LXC). |
| Storage check (FSTRIM) | Releases unused storage blocks on supported storage media (e.g. SSD) every Saturday at 04:00. Not in containers (Docker/OCI, Kubernetes, Home Assistant app, LXC). |
| Custom Storage Path | Custom storage path instead of the USB medium, e.g. for diagram data and – unless a separate backup storage path is set – the automatic backups (requires restart, see [Expert Features](en.Expert-Features#individual-diagrambackup-storage-path)). |
| Mediola NEO-Server Autostartup | Automatically starts the Mediola NEO server during startup if it has been configured. |
| CloudMatic Autostartup | Automatically sets up and starts the CloudMatic service during startup. |
| IP address (HB-RF-ETH) | IP address of an `HB-RF-ETH` in use (requires restart, see [HB-RF-ETH Connection](en.Expert-Features#hb-rf-eth-connection)). |

**Expert Options**

| Option | Description |
| --- | --- |
| Hide DevConfig-Button | Hides the "DevConfig" button in the control panel. |

The settings are each stored as files under `/etc/config` (e.g. `NoCronBackup`, `CronBackupPath`, `disableLED`, `AllowExternalAccess`) and can alternatively also be set via SSH.

---

## Remote Access via Tailscale

For secure remote access to OpenCCU from on the road – without port forwarding in the router – OpenCCU includes an integrated **[Tailscale](https://tailscale.com/) VPN** client. A (free) Tailscale account is required.

1. In the WebUI under **Settings → Control panel → Network settings**, enable the **Tailscale VPN functionality** option and apply the settings.
2. Then click **Authentication**. The Tailscale login page opens, via which OpenCCU is connected to your own Tailscale account and added to your personal VPN network.
3. Afterwards, OpenCCU is accessible from all devices connected to the same Tailscale network via its Tailscale IP address (or its Tailscale name).

Access via the Tailscale network is treated as local access by the OpenCCU firewall. If the VPN connection is interrupted, the alarm message `WatchDog: tailscale0-down` is generated.

---

## Installing a Certificate of a Private PKI

For encrypted HTTPS connections, OpenCCU automatically generates its own self-signed certificate. If you run your **own PKI** and have already distributed the **root certificate** to your devices, you can use a **certificate signed by your CA** instead. This requires the **file layout/format expected by the web server**:

- The file must be named **`server.pem`**.
- The contents are stored in **one** PEM file in **this order**:
  1. **Server certificate**
  2. Certificates of the **intermediate CAs** (if any)
  3. **Private key** of the server certificate

  The server certificate must be in the **first position**, since the web server and the check for an expiring certificate use the first certificate in the file as the server certificate. The root certificate of the CA is not required.

An example layout (insert each PEM block completely):

```
-----BEGIN CERTIFICATE-----
…server certificate…
-----END CERTIFICATE-----
-----BEGIN CERTIFICATE-----
…certificate of the intermediate CA…
-----END CERTIFICATE-----
-----BEGIN PRIVATE KEY-----
…content of the private key…
-----END PRIVATE KEY-----
```

> **Note:** If the certificate stored in `server.pem` expires in less than 24 hours or is invalid, OpenCCU automatically replaces it with a newly generated self-signed certificate the next time the web server starts. The previous certificate is saved as `server.pem_YYYYMMDD`. A certificate that is about to expire is also reported with the alarm message `WatchDog: lighttpd-expired-sslcert`.

### Upload

- **Via the WebUI:** Under **Settings → Control panel → Network settings**, select the `server.pem` file and transfer it via **Upload**. The web server is then restarted automatically.
- **Via SCP:** Alternatively, the file can be copied to the system via `scp`:
  ```bash
  scp server.pem root@<openccu-DNS-name-or-IP>:/usr/local/etc/config/
  ```
  After an upload via SCP, the web server is **not** restarted automatically. The new certificate only becomes active after restarting the web server:
  ```bash
  /etc/init.d/S50lighttpd restart
  ```
