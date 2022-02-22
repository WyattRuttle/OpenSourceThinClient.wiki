# Ubuntu Kiosk
## What is a Kiosk?
A kiosk is a full-screen application running on a secure/low privilege device, with the sole purpose of providing one specific function. 
## How does this fit our project?
For this project we are considering using Ubuntu kiosk in combination with a live boot persistent USB. Ubuntu Kiosk will make the image on our flash drive become more secure, low privelege, and will display our four option menu on start. Most Kiosks made using Ubuntu boot into a modified chromium browser that then display the information. This is because most kiosk are used for customers to see maps, fill out forms, and perform simple tasks. To make this work for our project, our kiosk will not boot into chromium. Our kiosk will boot into our custom YAD menu that displays our four programs and allows the user to then RDP into another machine. 
## Kiosk Creation Process
1. create user named "kiosk"
2. Install applications for menu:
* Remmina
* X2Go
* WireGuard
3. Setup Auto Login
* Edit lightdm.conf `sudo nano /etc/lightdm/lightdm.conf`
> `[SeatDefaults]
autologin-user=kiosk
autologin-user-timeout=0
user-session=ubuntu
greeter-session=unity-greeter`

* Run `sudo mkdir /etc/lightdm/lightdm.conf.d && sudo nano /etc/lightdm/lightdm.conf.d/50-myconfig.conf`
> `[SeatDefaults]
autologin-user=kiosk`
4. Setup script that will run on Boot
`sudo mkdir /home/kiosk/.config/autostart && sudo nano /home/kiosk/.config/autostart/kiosk.desktop`
> * [Script Option 1](https://obrienlabs.net/setup-kiosk-ubuntu-chromium/)
> * [Script Option 2](https://gist.githubusercontent.com/anonymous/5bba6c9b6425a42b4ea1/raw/78ae9637d7ab6a16297fd50b5a5139296a2a9069/setup_kiosk.sh)

* Make the script executable: `chmod +x kiosk.sh`
5. Remove Cursor to clean up menu
  * An optional step of this process is to download "Unclutter" which would remove the cursor from the screen. Since our project is to create a menu this could clean up the look of our OS.







