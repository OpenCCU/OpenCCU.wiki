<img src="images/ha/ha-integration-step0.png" width="400px" align="right">

After having installed OpenCCU either as a native [Home Assistant Add-on](Installation-HomeAssistant) or as a [standalone CCU operating system](Installation) Home Assistant (HA) can be additionally used as a third-party smarthome automation system by connecting it directly to a HomeMatic CCU including OpenCCU. This will then allow to control all your HomeMatic/homematicIP devices directly from Home Assistant and also use all the different automation possibilities Home Assistant provides.

The following documentation explains how to setup the HomeMatic/homematicIP Integration within Home Assistant as soon as you have OpenCCU correctly running either as a HA Add-on or as a standalone CCU system.

## Home Assistant Community Store (HACS) Setup
To be able to bind/connect your Home Assistant installation to a OpenCCU system the so-called Home Assistant Community Store (HACS) has to be previously installed so that HomeMatic/homematicIP devices can be integrated into your HA installation. The following step will quickly guide you through the process of setting up HACS within your existing Home Assistant installation:

1. **Enable 'Advanced Mode' in HA**: As a first step, make sure you have the `Advanced Mode` enabled in your Home Assistant setup. This is required for the next coming step where you will have to install a SSH Add-on to install HACS afterwards. To do so, click your username in the  bottom-left corner of the Home Assistant web interface, then scroll down until you find `Advanced Mode`: ![](images/ha/ha-integration-step1.png)
2. **Install 'SSH & Web Terminal' Add-on**: To be able to install HACS you need a possibility to execute a command within the context of Home Assistant. For this you should have a SSH Terminal session Add-on installed. Preferably, you can install the `SSH & Web Terminal` Add-on from the Community Add-on section.  To do so, go to `Configuration -> Add-ons -> Add-on Store` and search for 'SSH'. Then select the `SSH & Web Terminal` Add-on and install it accordingly: ![](images/ha/ha-integration-step2.png)
3. **Setup SSH Password**: Once the SSH Add-on is installed make sure to switch to the `Configuration` tab of the Add-on and then setup either an authorized SSH key or dedicated password for being able to connect via SSH: ![](images/ha/ha-integration-step4.png)
4. **Open SSH Add-on Web UI**: Afterwards make sure to start the new SSH Add-on and then open the Web UI of the Add-on so that you will be forwarded to a terminal session within Home Assistant: ![](images/ha/ha-integration-step6.png)
5. **Execute HACS Installation**: Once the terminal session to your HA is established, you have to enter the following command-line and execute it to execute the HACS installation:
   ```sh
   wget -O - https://get.hacs.xyz | bash -
   ```
   ![](images/ha/ha-integration-step7.png)
6. **Restart Home Assistant**: To finalize the HACS installation, make sure to reboot your Home Assistant installation, preferably by rebooting your whole Home Assistant host or just the core engine: ![](images/ha/ha-integration-step8.png)
7. **Add new 'HACS' integration**: After the successful restart of Home Assistant make sure to change to `Configuration -> Devices & Services` and press `+ Add integration`. In the integration list, make sure to search for `HACS` and then select it accordingly. Once you are going to install the new integration make sure to tick all checkboxes you may be asked so that you understand the deal when using HACS: ![](images/ha/ha-integration-step9.png)
8. **Install HACS integration**: To be able to install and use the new HACS integration, make sure to authenticate it using your `github.com` account since the whole HACS functionality heavily relies on github to be used as a repository service: ![](images/ha/ha-integration-step11.png)
9. **Access HACS UI**: After successful installation of the new HACS integration a new `HACS` top-level item in your HA menubar should appear, which means that HACS is now correctly installed: ![](images/ha/ha-integration-step13.png)
10. **Finalize HACS Setup**: To finalize the HACS setup you will have to make sure to perform a final restart of Home Assistant by using `Configuration -> Settings -> Check Configuration` first and then press `Restart` afterwards to make sure that Home Assistant will be restarted a last time: ![](images/ha/ha-integration-step14.png)
    ***Warning:*** After a fresh HACS installation/setup you will have to keep your Home Assistant running for about 10-15 minutes so that HACS can fetch all necessary third-party repository information from github. Depending on your connection speed and github use, this can take a long time until HACS has correctly fetched all necessary information in the background.

## 'Homematic(IP) Local for OpenCCU' Integration Setup
After having correctly installed HACS as the base platform for third-party integration setups, you can now proceed with the installation of the `Homematic(IP) Local for OpenCCU` integration by performing the following steps. This new integration will then allow you to connect your Home Assistant to any "HomeMatic/homematicIP CCU" device including OpenCCU installed as a native Home Assistant Add-on or as a standalone system:

1. **Add custom repository to HACS**: To be able to install the `Homematic(IP) Local for OpenCCU` integration within HACS you have to add a custom repository path to HACS. To do so,  go to `HACS -> Integrations` and then press the three vertical dots on the top-right corner. Then a drop-down menu should appear in which you should be able to select `Custom repositories`: ![](images/ha/ha-integration-step15.png)
   ***Note:*** Please note, that in case the `Custom repositories` item is not selectable your HACS installation is still fetching additional information in the background. So please wait some minutes until this item can actually be selected and is NOT greyed out.
2. **Add 'Homematic(IP) Local for OpenCCU' as a repository**: In the `Custom repositories` pop-up window, make sure to add the URL to the `Homematic(IP) Local for OpenCCU` repository and select `Integration` as a category:
   ```
   https://github.com/SukramJ/homematicip_local
   ```
   ![](images/ha/ha-integration-step16.png)
3. **Add 'Homematic(IP) Local for OpenCCU' repository**: After adding the `Homematic(IP) Local for OpenCCU` repository to HACS, you should be able to press the `+ Explore & Download Respositories` button within `HACS -> Integrations` and then enter `homematic` as a search pattern to find and select the `Homematic(IP) Local for OpenCCU` repository: ![](images/ha/ha-integration-step17.png)
4. **Download/Install latest version**: In the next pop-up window make sure to select the **latest** version (**not** 0.38.2 like in the screenshot) of the respository and press `Download` to finally download+install the `Homematic(IP) Local for OpenCCU` repository within HACS: ![](images/ha/ha-integration-step18.png)
5. **Collect OpenCCU hostname**: In case you want to use the new `Homematic(IP) Local for OpenCCU` integration to connect to a OpenCCU install within Home Assistant, make sure to change to `Configuration -> Add-ons` and then select `OpenCCU CCU` and make sure to write down the displayed hostname of the running add-on install. Also make sure that the add-on is actually running and working correctly: ![](images/ha/ha-integration-step20.png)
6. **Setup CCU Firewall**: To allow the new 'Homematic(IP) Local for OpenCCU' integration to access all necessary Homematic XML-RPC and Scripting APIs on your OpenCCU, you should make sure that you have the [necessary firewall ports](https://github.com/SukramJ/homematicip_local?tab=readme-ov-file#firewall-and-required-ports) open in `Settings -> Firewall configuration`. Take special care that the XML-RPC and Scripting APIs are accessible from the HomeAssistant host you are installing the integration to.
5. **Install 'Homematic(IP) Local for OpenCCU' integration**: Now that this new HACS installed integration is ready for you, change to `Configuration -> Devices & Services` and press `+ Add integration`. In the following pop-up window make sure to enter `homematic` as a search pattern again and then select the `Homematic(IP) Local for OpenCCU` integration for install: ![](images/ha/ha-integration-step19.png)
6. **Configure the 'Homematic(IP) Local for OpenCCU' Integration:**  
In the configuration window that appears after installing the integration, provide the required details to connect to your OpenCCU device:

- Enter the **CCU Username** and **CCU Password**. These credentials must exactly match an existing user with full admin privileges defined in your CCU WebUI.  
  **Important:** The username and password are **case-sensitive**, and the **password may not work properly if it contains special characters**. If you encounter login issues, consider using a simpler password without special characters.
- For **CCU Hostname/IP-Address**, enter the hostname or IP address of your CCU.  
  **Note:** If you're using OpenCCU as a Home Assistant add-on, use the internal Home Assistant hostname you noted earlier.

Your configuration should look similar to the following:  
![](images/ha/ha-integration-step21.png)
7. **Interface setup**: In the next pop-up you will be prompted for selecting which communication interfaces (BidCos-RF, homematicIP, VirtualGroups, etc.) your CCU device provides. Make sure to select all the different interfaces your CCU has available. Do __not__ select interfaces for devices you don't have, as this may result in errors during startup: ![](images/ha/ha-integration-step22.png)
8. **Finalize setup**: After having entered the correct user credentials and homematic interface setup, the next pop-up should present you all the found HomeMatic/homematicIP devices within your OpenCCU. You can now either assign an `Area` for each devices within this popup or assign them later on and just press `Finish` to finalize the setup: ![](images/ha/ha-integration-step23.png)
9. **Verify functionality**: To be able to verify a correct functionality of the new integration, you should now see the new `Homematic(IP) Local for OpenCCU` integration listed in the `Configuration -> Devices & Services` list including the number of devices, services and entities that have been fetched from the OpenCCU CCU: ![](images/ha/ha-integration-step24.png)
10. **Display device parameters**: To view any parameters of Homematic devices being identified you can now press on the number of devices display and then select any of the device to display diagnostic information. For example, here you can see the `DutyCycle Level` and `Carrier Sense Level` being display for a `HmIP-RFUSB` used within the queried OpenCCU: ![](images/ha/ha-integration-step25.png)

Following these installation steps and setups you should then be able to see and use all your HomeMatic/homematicIP devices within Home Assistant and add them to any automation or Lovelace display card just as you do for any other devices added through other integrations.

## Additional Resources
If you need more assistance on the topic of HomeAssistant Add-on installation, please have a look at the following external resources:

#### YouTube-Video on "OpenCCU AddOn auf Home Assistant installieren und einrichten 2022" (🇩🇪)
[![OpenCCU AddOn auf Home Assistant](https://img.youtube.com/vi/6HNJyGrAEmQ/mqdefault.jpg)](https://www.youtube.com/watch?v=6HNJyGrAEmQ)