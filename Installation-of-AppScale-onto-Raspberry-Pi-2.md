## Installation of AppScale onto Raspberry Pi 2 Ubuntu

This page provides instructions on installing AppScale onto a Raspberry Pi 2 single-board computer running a fresh installation of Ubuntu 14.04 LTS.

### Items needed

This installation will require the following items:
* A Raspberry Pi 2 single-board computer
* A MicroSD memory card with at least 16 Gb of memory
* A way to communicate with the shell terminal of the Raspberry Pi 2
* An Internet connection
* A way to image Ubuntu onto the MicroSD card
    * A separate computer to install additional programs
    * The SDFormatter program
    * The Win32DiskImager program
* A working power source

These instructions assume that you understand how to:
* Communicate with the shell terminal of the Raspberry Pi 2
* Connect the Rasberry Pi 2 to the internet
* Connect your Raspberry Pi 2 to a power source
* Pay your electricity bill so that your Raspberry Pi 2 has power

### Imaging Ubuntu onto the MicroSD card

While there are multiple ways to image Ubuntu onto the MicroSD card, these instructions will specifically go over imaging Ubuntu from a Microsoft Windows based system.  For other methods, refer to the instructions at:

https://wiki.ubuntu.com/ARM/RaspberryPi#Download

First, we will need to format the MicroSD card.  These instructions will use SDFormatter downloadable from:

https://www.sdcard.org/downloads/formatter_4/

Instructions to install SDFormatter are included on the web site above.  Once SDFormatter has been installed onto your computer, format the MicroSD card.  To do this:

* Insert the MicroSD card into your separate computer (from the Raspberry Pi 2).
* Open the SDFormatter program (you may need to give administrator permissions for this application to run).
* Select the drive of your MicroSD card (make sure this is the drive for the MicroSD card that you are formatting and not other devices that may be plugged in to your computer).
* Click on the "Format" button.
* The program will ask for confirmation that you want to format your MicroSD card.  Click on "OK" for both of these dialog boxes.
* When the program has completed formatting the MicroSD card, click on "OK" on the resulting message box.
* Exit the SDFormatter program by clicking on the "Exit" button of the main program window.

Once you have formatted the MicroSD card, you will need to download the Win32DiskImager program and install it onto your separate computer (from the Raspberry Pi 2).  The Win32DiskImager installation application can be downloaded from:

http://sourceforge.net/projects/win32diskimager/files/latest/download?source=navbar

Once the Win32DiskImager installation program has been downloaded to your separate computer, double-click the resulting program and run the installer.

The Ubuntu installation image that these instructions use can be downloaded from:

http://www.finnie.org/software/raspberrypi/2015-04-06-ubuntu-trusty.zip

Save the file onto your computer and unzip it.  This should result in a file on your computer named "2015-04-06-ubuntu-trusty.img".

Next, open the Win32DiskImager program and write the "2015-04-06-ubuntu-trusty.img" file to your MicroSD card.

* Double click on the Win32DiskImager program to run it.  You may need to provide administrator permissions to run the program.
* Make sure that the device with the MicroSD card is selected under the "Device" label.
* Click on the folder icon under the "Image File" label and provide the path to the "2015-04-06-ubuntu-trusty.img" file.
* Click on the "Write" button.
* The program will confirm whether you want to write the image onto the MicroSD card.  Click on the "Yes" button.
