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

to format the MicroSD card.  Instructions to install SDFormatter are included on the web site above.  Once SDFormatter has been installed onto your computer, format the MicroSD card.  To do this, open the SDFormatter program, 

The installation image that these instructions use can be downloaded from:

http://www.finnie.org/software/raspberrypi/2015-04-06-ubuntu-trusty.zip

Save the file onto your computer and unzip it.  This should result in a file on your computer named 2015-04-06-ubuntu-trusty.img.

Next, 
