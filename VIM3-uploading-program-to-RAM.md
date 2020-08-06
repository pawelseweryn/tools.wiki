If you would like to test new versions of bootloader or to simplify uploading i.e. of new kernel on your Khadas VIM3 board you can use tools from  
https://github.com/khadas/utils. You should install them before using this. I you would like to ask why to do it instead of burning to EMMC, please remember that MMC has limited writes (i.e. 3000, 500 - depending on used technology). 

There is a program inside aml-flash-tool/tools called "update" (i.e. https://github.com/khadas/utils/blob/master/aml-flash-tool/tools/linux-x86/update) which can be used to connect via USB and control board. You can use it both for control FSBL (First Stage BootLoader, so the bootloader which usually runs before u-boot) and to control u-boot. 

Example of usage in Linux (change the paths):
1. Make a link for easier usage in directory where you are building U-Boot:
ln -s /home/pawel/WORKING_DIRECTORY/utils/aml-flash-tool/tools/linux-x86/update /home/pawel/WORKING_DIRECTORY/khadas/bootloader/uboot/update
2. Download example script for running our build of U-Boot:
wget https://raw.githubusercontent.com/pawelseweryn/tools/master/kvim3/runtest/runtest -P /home/pawel/WORKING_DIRECTORY/khadas/bootloader/uboot
3. Goto path and make proper rigths to run:
cd /home/pawel/WORKING_DIRECTORY/khadas/bootloader/uboot/
chmod u+x runtest
4. Connect Khadas VIM3 board by USB to your PC
5. Run Khadas VIM3 board in upgrade mode (three presses on middle button)
6. Check if it has connected properly by lsusb (Amlogic Chip should be seen)
7. Run runtest - it uses just simple u-boot.bin from our build.

Now U-Boot should be uploaded to memory and then run. You can control U-Boot by command:  
./update bulkcmd "PLACE YOUR COMMAND"  
i.e.:  
./update bulkcmd "printenv" will print your U-Boot environment variables  

**Note:**  
Not every is working yet - i.e. in U-Boot 2015 there are some problems with I2C. I don't know also how to run normal console. 