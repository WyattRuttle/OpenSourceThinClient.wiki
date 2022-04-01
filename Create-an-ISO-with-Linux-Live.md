* First, download Linux live on the Linux machine you would like to create an iso of
* Linux live can be found [here](https://github.com/Tomas-M/linux-live/releases)
* `mkdir /a`
* `mv linux-live.zip /a`
* `unzip linux-live.zip`
* `nano config`
* The config should look similar to the one below, replace the name with the name you want to use
![](https://i.imgur.com/PZwZdXk.png)
* With the config setup, run the following:
* `cd bootfiles`
* `nano syslinux.cfg`
* Add `perch` to the end of the `APPEND` line and save \
![](https://i.imgur.com/qYkfTAB.png)
* `cd ..`
* Now run `./build` to create the files for the ISO and wait for it to finish
* Once that finishes, run `/tmp/gen thin-os iso.sh`
* The ISO will be created, and can be found in the /tmp folder. This can then be transferred and used to PXE boot or boot on a host.