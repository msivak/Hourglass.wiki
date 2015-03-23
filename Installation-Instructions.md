The Hourglass contains an Arduino so depending on your operating system you can see the installation instructions:

# Windows
Installing drivers for the Arduino Uno or Arduino Mega 2560 with Windows 7, Vista, or XP:

* Plug in your board and wait for Windows to begin it's driver installation process. After a few moments, the process will fail, despite its best efforts
* Click on the Start Menu, and open up the Control Panel.
* While in the Control Panel, navigate to System and Security. Next, click on System. Once the System window is up, open the Device Manager.
* Look under Ports (COM & LPT). You should see an open port named "Arduino UNO (COMxx)". If there is no COM & LPT section, look under "Other Devices" for "Unknown Device". NOTE THE PORT NAME, YOU WILL NEED IT LATER!
* Right click on the "Arduino UNO (COmxx)" port and choose the "Update Driver Software" option.
* Next, choose the "Browse my computer for Driver software" option.
* Finally, navigate to and select the driver file named "arduino.inf", located in the "Drivers" folder of the * Arduino Software download (not the "FTDI USB Drivers" sub-directory). If you are using an old version of the IDE (1.0.3 or older), choose the Uno driver file named "Arduino UNO.inf"
* Windows will finish up the driver installation from there.

# MacOS

It should be plug and play, see if the LCD on the Hourglass lights up when plugged in.