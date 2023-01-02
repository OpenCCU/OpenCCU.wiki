<img src="images/rpi/rpi-schritt0.png" width="250px" align="right">

These instructions can be used if you want to use RaspberryPi (or similar) hardware as a platform for RaspberryMatic.

## Installation

1. **Install Raspberry Pi Imager**: To install RaspberryMatic on a microSD card, you must first install a recent version of *Raspberry Pi Imager*: https://github.com/raspberrypi/rpi-imager/releases/latest
   ![](images/rpi/rpi-schritt1.png)
2. **Select a RaspberryMatic Release**: Select "CHOOSE OS" in "Raspberry Pi Imager", then `Other specific-purpose OS` -> `Home assistants and home automation`. Select "RaspberryMatic": ![](images/rpi/rpi-schritt2.png)
3. **Select Hardware**: After choosing "RasbperryMatic" pick the version suitable for your RaspberryPi (like) hardware: ![](images/rpi/rpi-schritt3.png)
4. **Select SD card**: Select the microSD card that you have inserted into you PC/laptop: ![](images/rpi/rpi-schritt4.png)
5. **Write SD card**: Click "WRITE" to erase everything from your SD card and replace it with the RaspberryMatic image: ![](images/rpi/rpi-schritt5.png)
6. **Install SD card in Raspberry Pi**: Remove the SD card from the PC and insert it into the Raspberry Pi.
7. **Install Wireless device**: If needed; attach a compatible HomeMatic-Wireless module to the GPIO pins or USB port of your RaspberryPi.
8. **Start RaspberryMatic**: Power up the RaspberryPi by connecting it to a power supply.
9. **Wait for boot**: When the RaspberryPi is started up the red LED will start blinking regularly.
10. **Startup completed**: When the green LED on the RaspberryPi blinks regularly the system has started.
11. **Connect to WebUI**: Go to https://homematic-raspi/ – in a web browser to view the RaspberryMatic interface where you can start configuring your HomeMatic system.
