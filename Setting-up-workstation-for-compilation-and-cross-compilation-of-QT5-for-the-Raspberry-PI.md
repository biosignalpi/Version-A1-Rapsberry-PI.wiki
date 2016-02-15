This guide is a modified version of the following article
<http://www.ics.com/blog/building-qt-5-raspberry-pi>
with help from
<http://stackoverflow.com/questions/19162072/installing-raspberry-pi-cross-compiler>
copies of the html-pages can be found in the Miscellaneous folder.


##Setting up a cross-compilation toolchain
    $ mkdir ~/raspberry
    $ cd ~/raspberry 
    $ git clone https://github.com/raspberrypi/tools.git
##Preparing the SD-card. 
download the desired version of raspbian from http://www.raspberrypi.org/downloads/
unzip the downloaded software and rename it to a working name.
In this example the Raspbian img is called raspberry-working-image.img




    ./fixQualifiedLibraryPaths /mnt/rasp-rootfs $HOME/raspberry/tools/arm-bcm2708/gcc-linaro-arm-linux-gnueabihf-raspbian-x64/bin/arm-linux-gnueabihf-gcc 




