### Steps:

1. Install ARM toolchain to cross compile Linux. 

Download here https://github.com/DiUS/arm-cs2011.03-42-toolchain

      # sudo mkdir /opt/CodeSourcery/Sourcery_G++_Lite
      # sudo cp -R arm-2011.03/* /opt/CodeSourcery/Sourcery_G++_Lite
      # rm -r arm-2011.03
      # rm arm-2011.03-41-arm-none-linux-gnueabi.src.tar
      # gedit ~/.bashrc

The last command in the script will open your .bashrc file. You can add the following text to the bottom of the file to make it easy to access CodeSourcery in the future.

export PATH=/opt/CodeSourcery/Sourcery_G++_Lite/bin:$PATH 

Note: There are different ways to install the ARM toolchain. You can search from internet steps how to install the toolchain. 


2. Download the Linux kernel (linux-imx53_tz) modified by Genode Labs.
 

       # make CROSS_COMPILE=/opt/CodeSourcery/Sourcery_G++_Lite/bin/arm-none-linux-gnueabi- ARCH=arm imx5_android_tz_defconfig

       # make CROSS_COMPILE=/opt/CodeSourcery/Sourcery_G++_Lite/bin/arm-none-linux-gnueabi- ARCH=arm -j4 uImage


3. From Genode Build Directory run the following command to copy and use the compiled Linux uImage

       # dd if=<path_to_linux_dir>/arch/arm/boot/uImage of=bin/linux bs=64 skip=1


### Note:

In case of this error or similar

/tmp/cc0tlN1r.s:61: Error: selected processor does not support ARM mode `smc #0'
scripts/Makefile.build:230: recipe for target 'drivers/video/mxc/mxc_ipuv3_fb.o'

The solution is to add 

      asm(".arch_extension sec\n\t");
 
before the call to the asm volatile method.
