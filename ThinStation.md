# ThinStation
## What is ThinStation?
ThinStation is an Open Source thin client operating system. This OS supports all major connectivity protocols. The software is lightweight and customizable.
Thinstation has low requirements and does not require a hard drive to boot.
## How will this work for our project? 
ThinStation will act as a great fit for this project since it has low requirements, is open source, compatible with PXE boot,  does not require a harddrive and is fully customizable. The plan for this software is to customize it to a barebones install that only contains what we will need for this project (RDP, SSH, PXE support, etc.) The programs we plan to use for RDP will be preinstalled on the OS so that when booted from a USB or PXE the modified ThinStation OS will be everything we need. After this, a program will be written that runs on startup. This program will be a simple menu that only allows for RDP using the four provided RDP software solutions. 
***
### Sources
https://thinstation.github.io/thinstation/ 