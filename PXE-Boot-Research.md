### What is PXE Boot?
* Short for preboot execution environment
* PXE boot is a set of standards that allow a computer to load an operating system over a network connection
* PXE boot itself is not an operating system or application, it is rather a feature baked into the BIOS of a computer's motherboard
### How does PXE Boot work?
* Firstly, the client computer must support PXE boot (this functionality is quite common in modern computers)
* The client must be connected to a network where a bootable image is accessible
* The network the client is connected to must be configured to use DHCP and TFTP as these are essential to initiate and use PXE boot.
* The DHCP server has to use options 66 and 67 to advertise the PXE boot server's IP to the network
### What is the process to boot via PXE boot?
* The client computer turns on and the BIOS initiates PXE boot
* The client broadcasts a DHCP request and a PXE request
* The DHCP server responds to the client with an IP address for the client. Along with this, it replies with the IP address of the PXE server that contains the images.
* The client requests and downloads the image via TFTP. Once downloaded, the image is booted on the client's computer.
### What is PXE boot used for?
* PXE boot can be used to deploy an image over a network to many hosts quite easily
* Diskless thin client computers can load an OS each boot. A diskless thin client does not have local storage and rather uses the PXE boot image to boot each time. (this is similar to the goal of this project)
### PXE boot setup requirement
* An ISO of the OS you would like to boot over the network
* A machine to run as the PXE boot server, this stores the images
* Useful links for PXE boot setup
  * https://www.howtoforge.com/ubuntu_pxe_install_server
  * https://www.vercot.com/~serva/default.html
### Sources
https://www.techtarget.com/searchnetworking/definition/Preboot-Execution-Environment
https://www.manageengine.com/products/os-deployer/pxe-preboot-execution-environment.html