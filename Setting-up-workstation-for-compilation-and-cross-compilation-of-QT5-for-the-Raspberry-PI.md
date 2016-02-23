This guide is a modified version of the following article
<http://www.ics.com/blog/building-qt-5-raspberry-pi>
with help from
<http://stackoverflow.com/questions/19162072/installing-raspberry-pi-cross-compiler>
copies of the html-pages can be found in the Misc folder.


##Downloading a cross-compilation toolchain
```shell
$ mkdir ~/raspberry
$ cd ~/raspberry 
$ git clone https://github.com/raspberrypi/tools.git
```

##Preparing the SD-card. 
download the desired version of raspbian from <http://www.raspberrypi.org/downloads/>
unzip the downloaded software and rename it to a working name.
In this example the Raspbian img is called raspberry-working-image.img
After the image has been saved to the computer the image needs to be written to the SD-card used as a harddrive for the Raspberry PI. 

In order the image to the SD-Card one needs to perform these commands.
Extract and rename the image previously downloaded. We rename it to keep track of the image we are working on.


Determine what device the SD card reader is. There are various ways to do this, one way is looking at the last few lines of dmesg output after inserting the card. In the following case, the device is sdb. Make sure you know the correct device to use with the subsequent dd command, or you could lose all your data.


**Repeat: Make sure you know the correct device to use with the subsequent dd command, or you could lose all your data.**

    $ dmesg
    ...
    [ 2838.088974] sd 7:0:0:0: [sdb] No Caching mode page present
    [ 2838.088981] sd 7:0:0:0: [sdb] Assuming drive cache: write through
    [ 2838.088986] sd 7:0:0:0: [sdb] Attached SCSI removable disk

It is also possible to determine the name using 

`$ sudo fdisk -l`
    
* Burn the image. Correct for any path and device differences in the following command.
**VERY IMPORTANT to verify that /dev/sdb/ is the correct path to the SD-Card. The path may change between reboots.** 
```sh
$ sudo dd bs=4M if=raspberry-working-image.img of=/dev/sdb   
462+1 records in   
462+1 records out   
1939865600 bytes (1.9 GB) copied, 404.52 s, 4.8 MB/s
```
Remove the SD card and insert it into the Raspberry Pi. Boot the Raspberry Pi. Verify that it boots correctly to the Raspi-config screen.
Turn on ssh while you are in this screen, as well as any other options you might desire (keyboard layout, timezone, etc).
Exit the Raspi-config screen to a command prompt. Run ifconfig to determine the Raspberry's network address. The raspberry's network address can be used to connect to the RPI through ssh.
```
$ ssh pi@[ip-address of RPI]
pi@[ip-address of RPI] password: raspberry
pi$
```
To setup the RPI it is neccessary to update, upgrade and install a number of packages to the RPI and the workstation. The script aptGet.sh in the projects *System Files* folder will manage upgrading and installing of the necessary packages for development. The script should be run for both the workstation and the RPI.
`$ sh aptGet.sh`
    
##Setting up the cross-compilation
Building software on the Raspberry Pi will be too slow, thus we will need to return to our workstation and use our cross-compile toolchain to perform the remainder of the work.
    
* First, cleanly shutdown the Raspberry Pi.
    
`pi$ sudo shutdown -h now`

* Insert the SD card in the host workstation and copy the card contents back to our working image file. Note that this will create an image the size of the SD card, so make sure you have enough room. Correct for any path and device differences in the following command.
```shell
$ sudo dd if=/dev/sdb of=raspberry-working-image.img  
7761920+0 records in  
7761920+0 records out   
3974103040 bytes (4.0 GB) copied, 253.641 s, 15.7 MB/s  
```
* You will need the offset for the Linux image to mount it. If it's not otherwise provided with the download, you can determine it using losetup. There are 512 bytes per sector, so in the example below the offset is 122880 * 512 = 62914560.

```shell
$ sudo /sbin/losetup /dev/loop0 raspberry-working-image.img  
$ sudo /sbin/fdisk -l /dev/loop0  
...  
Device Boot      Start         End      Blocks   Id  System  
/dev/loop0p1            8192      122879       57344    c  W95 FAT32  
/dev/loop0p2         122880     3788799     1832960   83  Linux  
...  
$ sudo /sbin/losetup -d /dev/loop0  
```

* Now create a mount point and mount the image:
    
```shell 
$ sudo mkdir /mnt/rasp-rootfs   
$ sudo mount -o loop,offset=62914560 \   
raspberry-working-image.img /mnt/rasp-rootfs   
$ ls /mnt/rasp-rootfs   
bin   dev  home  lost+found  mnt  proc  run   selinux  sys  usr   
boot  etc  lib   media       opt  root  sbin  srv      tmp  var  
```
    

* Apply the fixQualifiedLibraryPaths script, the script can be found in the 'System Files' folder. This fixes the symlinks in the mounted image to be relative instead of absolute. The command is: fixQualifiedLibraryPaths target-rootfs path-to-target-toolchain-compiler

`$ sudo ./fixQualifiedLibraryPaths /mnt/rasp-rootfs $HOME/raspberry/tools/arm-bcm2708/gcc-linaro-arm-linux-gnueabihf-raspbian-x64/bin/arm-linux-gnueabihf-gcc`  


* Finally we need to make some miscellaneous fixes.

```shell
$ sudo ln -s \   
 /mnt/rasp-rootfs/opt/vc/include/interface/vmcs_host/linux/vchost_config.h \   
 /mnt/rasp-rootfs/opt/vc/include/interface/vmcs_host/vchost_config.h  
```

##Building Qt5 for the workstation and RPI 
In order to be able to build Qt5 applications for the RPI the Qt framework needs to be built for both the workstation and the RPI.  
To help with this the script installQt5-5-Workstation-And-RPI.sh in the 'System Files' folder will build Qt.
To use the script one needs to use the same cross-compiler and have it in a folder called raspberry in the home folder. The script also asumes that the raspberry image is mounted to /mnt/rasp-rootfs

`$ sh installQt5-5-Workstation-And-RPI.sh`  
   
   
##Burn the new Image
Last but not least the newly configured image needs to be written back to the SD-Card.
```shell
$ sync  
$ sudo umount /mnt/rasp-rootfs   
$ sudo dd bs=4M if=raspberry-working-image.img of=/dev/sdb  
947+1 records in  
947+1 records out   
3974103040 bytes (4.0 GB) copied, 672.988 s, 5.9 MB/s  
```

    


