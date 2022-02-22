# What is a bootable USB stick with persistent storage?
A bootable USB with persistent storage is a USB drive that will boot up an OS and will contain the files from the last time it is used. The actions performed while using the OS will be save to the USB and can be accessed again the next time the USB is used.
# How does this fit into our project?
A bootable USB with persistent storage will be the vector for creating our thin client. Whenever a PC is to be used as a thin client, the USB will be plugged in, ran via the BIOS, and our custom Ubuntu OS will boot up into our menu. The bootable USB we create will need persistent storage so that when we start up our machine it opens to our kiosk-like version of Ubuntu. 
## Process (creating from Windows)
* Install and open [Rufus](https://github.com/pbatard/rufus)
* select the Ubuntu ISO file
* Write the ISO
  * Change settings so that "Persistent partition size" is at least 6 GBs
* boot from USB via BIOS


