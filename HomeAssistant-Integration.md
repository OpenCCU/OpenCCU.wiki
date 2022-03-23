<img src="images/ha/ha-integration-step0.png" width="400px" align="right">

After having installed RaspberryMatic either as a native [Home Assistant Add-on](Installation-HomeAssistant) or as a sole [standalone CCU operating system](Installation) Home Assistant (HA) can be additionally used as a third-party smarthome automation central by connecting it directly to a HomeMatic CCU including RaspberryMatic. This will then allow to control all your HomeMatic/homematicIP devices directly from Home Assistant and also use all the different automation possibilities Home Assistant provides.

The following documentation explains how to setup the HomeMatic/homematicIP Integration within Home Assistant as soon as you have RaspberryMatic correctly running either as a HA Add-on or as a standalone CCU system.

## Home Assistant Community Store (HACS) Setup
To be able to bind/connect your Home Assistant installation to a CCU/RaspberryMatic system the so-called Home Assistant Community Store (HACS) has to be previously installed so that HomeMatic/homematicIP devices can be integrated into your HA installation. The following step will quickly guide you through the process of setting up HACS within your existing Home Assistant installation:

1. **Enable 'Advanced Mode' in HA:** As a first step, make sure you have the `Advanced Mode` enabled in your Home Assistant setup. This is required for the next coming step where you will have to install a SSH Add-on to install HACS afterwards. To do so, click your username in the  bottom-left corner of the Home Assistant web interface, then scroll down until you find `Advanced Mode`: ![](images/ha/ha-integration-step1.png)