# Install Ubuntu from USB Key to SD card on Intel Joule:
Before any first installation, you must make sure that your Joule BIOS firmware is up-to-date. If you need to update it, thanks to refer to this link: [BIOS Link](https://software.intel.com/en-us/flashing-the-bios-on-joule)

Install Ubuntu from USB key to SD card on Intel Joules is a 8 steps procedure but prior to applying it, you must make sure that you have all the components connected as follow :

![Joule connections](https://github.com/jcpince/bobby/blob/master/res/joule_install_connections_chart.jpg)



1. Boot the board and stop in BIOS (press F2 on the keyboard)

2. Navigate in Boot manager and select EFI USB device to start the Ubuntu installer 

3. In the bootloader menu, select “Try Ubuntu without installing”

4. When Ubuntu started, setup date and time before setting up the proxy (if necessary)

5.  Click on  “Install Ubuntu 16.04 LTS” and follow the first steps

6. When asked, select “erase disk and install Ubuntu”

7. Select the drive corresponding to the SD card (mmcblk0 in our case)

8. Continue the process until it asked for reboot

			Enjoy when reboot !!

And for people who want install Ubuntu on a USB disk, please refer to this link to install the bootloader: [Ubuntu on Joule](https://communities.intel.com/thread/106120)