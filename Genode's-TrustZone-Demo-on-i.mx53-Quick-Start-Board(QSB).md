### Steps:

1. To build Genode version 16.08, first install the packages and Genode tool-chain on your machine. Please note that some of the packages may be old.

_**Packages:**_

libsdl-dev, tcl, expect, autoconf2.64, autogen, bison, flex, g++, git, gperf, libxml2-utils, subversion, xsltproc, u-boot-tools, texinfo, libncurses5-dev

To install Genode tool-chain (http://genode.org/download/tool-chain) run the following commands:

    	# cd <genode-dir>
    	# tool/tool_chain arm

2. Build Genode:

Download Genode here - https://github.com/genodelabs/genode/tree/16.08
   	
        # cd <genode-dir>  
     	# ./tool/create_builddir hw_imx53_qsb_tz
    	# cd build/hw_imx53_qsb_tz/
    	# echo "SPECS += trustzone" >> etc/specs.conf
	# echo "RUN_OPT += --include image/uboot" >> etc/build.conf
    	# make run/tz_vmm

3. Create uImage manually if necessary

       # /usr/local/genode-gcc/bin/genode-arm-objcopy -O binary \ var/run/tz_vmm/image.elf var/run/tz_vmm/image.bin

       # mkimage -A arm -O linux -T kernel -C none -a 0x70010000 \ -e 0x70010000 -d var/run/tz_vmm/image.bin var/run/tz_vmm/uImage

4. Connect i.mx53 QSB to host machine via USB-to-serial cable (USB RS232 Cable):

       # sudo picocom -b 115200 -r -l /dev/ttyUSB0

5. Use the uImage created above to boot the board using u-boot commands:

       # ext2load mmc 0 addr uImage-file-path
       # bootm addr

Example:

       # ext2load mmc 0:1 0x71000000 /uImage
       # bootm 0x71000000

### NOTES:

The Genode build system never touches the source tree but generates object files, libraries, and programs in a dedicated build directory (in this case the build directory will be hw_imx53_qsb_tz).