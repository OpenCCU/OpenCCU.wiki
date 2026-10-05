<img src="images/ha/ha-integration-step0.png" width="400px" align="right">

After installing OpenCCU either as a **[Home Assistant app](en.Installation-HomeAssistant)** or as a **[standalone CCU operating system](en.Installation)**, you can connect **Home Assistant (HA)** directly to the **Homematic / Homematic IP** central unit. This lets you control all Homematic / Homematic IP devices from Home Assistant and use the extensive automation features of Home Assistant.

The connection is made via the **[Homematic(IP) Local for OpenCCU](https://github.com/SukramJ/homematicip_local)** integration, which is installed via the **Home Assistant Community Store (HACS)**. The guide below explains the setup once OpenCCU is up and running. Detailed information on the integration can be found in its **[documentation](https://sukramj.github.io/aiohomematic/user/homeassistant_integration/)**.

## Requirements

* A **current Home Assistant version** (the latest version of the integration requires a current Home Assistant version, see its documentation).
* A **user with administrator rights** in the OpenCCU WebUI. The password of this user may **only** contain the following characters: `A-Z`, `a-z`, `0-9` and `. ! $ ( ) : ; # -`. Other special characters are accepted by OpenCCU, but lead to login errors in the integration ("Password is not valid").
* The OpenCCU **firewall** must allow the Home Assistant system to access the required interfaces (see step 4 below).

---

## Home Assistant Community Store (HACS) Setup

To connect Home Assistant to OpenCCU, the **Home Assistant Community Store (HACS)** is required first, via which the integration is installed. If HACS is already installed, you can continue directly with the [integration setup](#homematicip-local-for-openccu-integration-setup).

> [!TIP]
> Instead of the installation via a terminal described below, HACS can also be installed under Home Assistant OS via the **"Get HACS"** app: add the app repository `https://github.com/hacs/addons`, install and start the **Get HACS** app under **Settings → Apps** and follow the instructions in the app's log. Then continue with step 6. For details see the **[HACS documentation](https://hacs.xyz/docs/use/download/download/)**.

1. **Enable Advanced Mode**
   In the Home Assistant web interface, click your **user profile** (bottom left) and enable **Advanced Mode**.
   ![](images/ha/ha-integration-step1.png)

2. **Install a "Terminal & SSH" app**
   Under **Settings → Apps**, open the app store, search for **SSH**, select a terminal app (e.g. **Advanced SSH & Web Terminal**) and install it.
   ![](images/ha/ha-integration-step2.png)

3. **Configure SSH access**
   In the app's **Configuration** tab, set up either an authorized SSH key or a password so you can connect to the command line.
   ![](images/ha/ha-integration-step4.png)

4. **Open the terminal**
   Start the app and open its **Web UI** to get a terminal session inside Home Assistant.
   ![](images/ha/ha-integration-step6.png)

5. **Install HACS**
   In the terminal, run the following command to install HACS:
   ```sh
   wget -O - https://get.hacs.xyz | bash -
   ```
   ![](images/ha/ha-integration-step7.png)

6. **Restart Home Assistant**
   Restart Home Assistant (**Settings → System → Restart**) to complete the HACS installation.
   ![](images/ha/ha-integration-step8.png)

7. **Add the HACS integration**
   Under **Settings → Devices & services**, click **+ Add integration**, search for **HACS** and add the integration. Confirm the prompts shown.
   ![](images/ha/ha-integration-step9.png)

8. **Authorize HACS with GitHub**
   HACS uses GitHub as the source of its repositories. To complete the setup, sign in with your **github.com** account and confirm the device code shown.
   ![](images/ha/ha-integration-step11.png)

9. **Open HACS**
   After the installation, a separate **HACS** entry appears in the Home Assistant sidebar.
   ![](images/ha/ha-integration-step13.png)

10. **Finalize the setup**
    Under **Developer tools → YAML**, click **Check configuration** and then **restart** Home Assistant once more.
    ![](images/ha/ha-integration-step14.png)

> **Note:** After a fresh HACS installation, keep Home Assistant running for **10–15 minutes** so HACS can fetch the repository data from GitHub. Depending on the connection, this may also take longer.

---

## "Homematic(IP) Local for OpenCCU" Integration Setup

With HACS installed, you can now install the **Homematic(IP) Local for OpenCCU** integration and connect Home Assistant to OpenCCU (app or standalone system):

1. **Find the integration in HACS**
   In **HACS**, search for **homematic** and select **Homematic(IP) Local for OpenCCU**.
   ![](images/ha/ha-integration-step17.png)

2. **Download the latest version**
   In the following dialog, select the **latest** version (ignore the version shown in the screenshot) and install it via **Download**. Then restart Home Assistant.
   ![](images/ha/ha-integration-step18.png)

3. **Determine the hostname of the OpenCCU app** (only when using the Home Assistant app)
   Under **Settings → Apps**, select the **OpenCCU** app and note the **hostname** shown there (e.g. `xxxxxx-openccu`). Make sure the app is running.
   ![](images/ha/ha-integration-step20.png)

4. **Open the OpenCCU firewall**
   In the OpenCCU WebUI under **Settings → Control panel → Configure firewall**, make sure that the **Homematic XML-RPC API** and the **Remote Homematic-Script API** are reachable from the Home Assistant system. Among others, the integration uses the XML-RPC ports **2000–2010** as well as **80/443** (JSON-RPC). The complete list of required ports can be found in the [documentation of the integration](https://github.com/SukramJ/homematicip_local?tab=readme-ov-file#firewall-and-required-ports).

5. **Add the integration in Home Assistant**
   Under **Settings → Devices & services**, click **+ Add integration**, search for **homematic** and select **Homematic(IP) Local for OpenCCU**.
   ![](images/ha/ha-integration-step19.png)

6. **Configure the integration**
   In the configuration dialog, provide:
   - **Username** and **password** of a user with administrator rights from the OpenCCU WebUI. Credentials are case-sensitive; the password may only contain the characters listed under [Requirements](#requirements).
   - **Hostname or IP address** of OpenCCU. For the Home Assistant app, use the **internal hostname** noted above.

   The configuration should look similar to this:
   ![](images/ha/ha-integration-step21.png)

7. **Select interfaces**
   Select the interfaces provided by OpenCCU (BidCos-RF, Homematic IP, virtual devices, etc.). Do **not** select interfaces for hardware that is **not present**, otherwise Home Assistant may report errors at startup.
   ![](images/ha/ha-integration-step22.png)

8. **Finish the setup**
   Home Assistant now lists all detected **Homematic / Homematic IP** devices of OpenCCU. An **area** can be assigned to each device right away or later; click **Finish** to complete the setup.
   ![](images/ha/ha-integration-step23.png)

9. **Verify functionality**
   The new **Homematic(IP) Local for OpenCCU** entry appears under **Settings → Devices & services** and shows the number of devices, services and entities found.
   ![](images/ha/ha-integration-step24.png)

10. **Inspect device parameters**
    Click the device count to get to the device list. There you can also inspect diagnostic parameters such as **Duty-Cycle Level** and **Carrier-Sense Level** (see [FAQ](en.FAQ#carrier-sense)) (example with `HmIP-RFUSB`):
    ![](images/ha/ha-integration-step25.png)

The **Homematic / Homematic IP** devices are now available in Home Assistant for automations, dashboards, etc.

> [!NOTE]
> If the integration was previously used for a **RaspberryMatic** add-on, only the hostname needs to be adjusted in the integration when switching to the OpenCCU app (see [Migration of the RaspberryMatic HA Add-on](en.Installation#migration-of-the-raspberrymatic-ha-add-on)).

---

## Additional Resources

- **[Documentation of the integration](https://sukramj.github.io/aiohomematic/user/homeassistant_integration/)**
- **YouTube (🇩🇪)** – "RaspberryMatic AddOn auf Home Assistant installieren und einrichten 2022" from the channel **simon42** (German, still under the former name RaspberryMatic)
  [![RaspberryMatic AddOn on Home Assistant](https://img.youtube.com/vi/6HNJyGrAEmQ/mqdefault.jpg)](https://www.youtube.com/watch?v=6HNJyGrAEmQ)
