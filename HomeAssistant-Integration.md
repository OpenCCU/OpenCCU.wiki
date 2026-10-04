<img src="images/ha/ha-integration-step0.png" width="400px" align="right">

After installing OpenCCU either as a native **[Home Assistant add-on](Installation-HomeAssistant)** or as a **[standalone CCU operating system](Installation)**, you can connect **Home Assistant (HA)** directly to your **Homematic / Homematic IP** CCU (including OpenCCU). This lets you control all Homematic / Homematic IP devices from Home Assistant and use HA’s extensive automation features.

The guide below explains how to set up the Homematic / Homematic IP integration in Home Assistant once OpenCCU is up and running (either as an HA add-on or as a standalone system).

---

## Home Assistant Community Store (HACS) setup

To connect your Home Assistant installation to OpenCCU, install the **Home Assistant Community Store (HACS)** first. HACS provides the third-party integration used to link HA with your CCU. Follow these steps:

1. **Enable Advanced Mode in HA**  
   In the Home Assistant web interface, click your **user profile** (bottom-left), then enable **Advanced Mode**. This is required to install and use a terminal/SSH add-on.  
   ![](images/ha/ha-integration-step1.png)

2. **Install the “SSH & Web Terminal” add-on**  
   Go to **Configuration → Add-ons → Add-on Store**, search for **SSH**, select **SSH & Web Terminal** (Community add-on), and install it.  
   ![](images/ha/ha-integration-step2.png)

3. **Configure SSH access**  
   In the add-on’s **Configuration** tab, set up either an authorized SSH key or a password so you can connect to the shell.  
   ![](images/ha/ha-integration-step4.png)

4. **Open the terminal**  
   Start the SSH add-on and open its **Web UI** to access a terminal session inside Home Assistant.  
   ![](images/ha/ha-integration-step6.png)

5. **Install HACS**  
   In the terminal, run the following command to install HACS:
   ```sh
   wget -O - https://get.hacs.xyz | bash -
   ```
   ![](images/ha/ha-integration-step7.png)

6. **Restart Home Assistant**  
   Reboot Home Assistant (either the full host or HA Core) to complete the HACS installation.  
   ![](images/ha/ha-integration-step8.png)

7. **Add the HACS integration**  
   Navigate to **Configuration → Devices & Services**, click **+ Add integration**, search for **HACS**, and add it. Accept the prompts/checkboxes as requested.  
   ![](images/ha/ha-integration-step9.png)

8. **Authorize HACS with GitHub**  
   HACS relies on GitHub as its repository backend. Sign in with your **github.com** account to complete the setup.  
   ![](images/ha/ha-integration-step11.png)

9. **Open the HACS UI**  
   After installation, a top-level **HACS** entry appears in the HA sidebar.  
   ![](images/ha/ha-integration-step13.png)

10. **Finalize HACS setup**  
    Go to **Configuration → Settings → Check Configuration** and then **Restart** Home Assistant once more.  
    ![](images/ha/ha-integration-step14.png)

> **Note:** After a fresh HACS install, keep Home Assistant running for **10–15 minutes** so HACS can fetch repository data from GitHub. Depending on your connection and GitHub, this may take a while.

---

## “Homematic(IP) Local for OpenCCU” integration setup

With HACS installed, you can now install the **Homematic(IP) Local for OpenCCU** integration and connect HA to your CCU (OpenCCU add-on or standalone):

1. **Find the repository in HACS**  
   In **HACS → Integrations**, click **+ Explore & Download Repositories**, search for **homematic**, and select **Homematic(IP) Local for OpenCCU**.  
   ![](images/ha/ha-integration-step17.png)

2. **Download / install the latest version**  
   In the pop-up, select the **latest** release (ignore the version shown in the screenshot) and click **Download** to install the integration via HACS.  
   ![](images/ha/ha-integration-step18.png)

3. **Collect your OpenCCU hostname** (if using the HA add-on)  
   Go to **Configuration → Add-ons**, select **OpenCCU CCU**, and note the **hostname** displayed there. Ensure the add-on is running correctly.  
   ![](images/ha/ha-integration-step20.png)

4. **Open CCU firewall ports**  
   In your CCU WebUI (**Settings → Firewall configuration**), ensure that the **XML-RPC** and **Scripting** APIs are reachable from the Home Assistant host. See the list of required ports here:  
   <https://github.com/SukramJ/homematicip_local?tab=readme-ov-file#firewall-and-required-ports>

5. **Add the integration in HA**  
   Go to **Configuration → Devices & Services**, click **+ Add integration**, search again for **homematic**, and select **Homematic(IP) Local for OpenCCU**.  
   ![](images/ha/ha-integration-step19.png)

6. **Configure the integration**  
   In the configuration dialog, provide:
   - **CCU Username** and **CCU Password** — an existing admin user from your CCU WebUI.  
     *Tip:* Credentials are **case-sensitive**. Passwords with special characters may cause issues in some environments; if login fails, try a simpler password.
   - **CCU Hostname/IP address** — the hostname or IP of your CCU. For the OpenCCU HA add-on, use the **internal HA hostname** you noted above.

   Your configuration should look similar to:  
   ![](images/ha/ha-integration-step21.png)

7. **Select interfaces**  
   Choose the communication interfaces your CCU provides (BidCos-RF, Homematic IP, VirtualGroups, etc.). Do **not** select interfaces for hardware you do not have, or HA may show errors at startup.  
   ![](images/ha/ha-integration-step22.png)

8. **Finish setup**  
   HA should now list all detected **Homematic / Homematic IP** devices from your CCU. You may assign an **Area** to each device in this dialog or later; click **Finish** to complete the setup.  
   ![](images/ha/ha-integration-step23.png)

9. **Verify functionality**  
   The new **Homematic(IP) Local for OpenCCU** entry appears under **Configuration → Devices & Services**, showing the number of devices, services, and entities discovered.  
   ![](images/ha/ha-integration-step24.png)

10. **Inspect device parameters**  
    Click the device count to browse your devices. You can inspect diagnostic parameters such as **Duty-Cycle Level** and **Carrier-Sense Level** (example with `HmIP-RFUSB`):  
    ![](images/ha/ha-integration-step25.png)

With these steps completed, your **Homematic / Homematic IP** devices should be available in Home Assistant for automations, dashboards (Lovelace), and more.

---

## Additional resources

If you need more help with the Home Assistant add-on installation, check this video (German):

**YouTube – “OpenCCU AddOn auf Home Assistant installieren und einrichten 2022” (🇩🇪)**  
[![OpenCCU AddOn auf Home Assistant](https://img.youtube.com/vi/6HNJyGrAEmQ/mqdefault.jpg)](https://www.youtube.com/watch?v=6HNJyGrAEmQ)
