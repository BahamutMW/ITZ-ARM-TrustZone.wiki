(Working for Genode 16.08, might work with other versions)

1. In $(BUILDDIR)/etc/build.conf uncommented this line
       
       REPOSITORIES += $(GENODE_DIR)/repos/libports

2. Execute the following

       cd $(GENODE_DIR)
       ./tool/ports/prepare_port libc

3. Inside $(BUILDDIR)/repos/os/src/server/tz_vmm/spec/imx53  add the following to target.inc
      
       LIBS     += libc

4. Add the header files you want such as #include <stdio.h> to main.cc inside 

       $(BUILDDIR)/repos/os/src/server/tz_vmm/spec/imx53

5. Add the dynamic linker to the files (XXX.lib.so - It can be found in your build-directory under bin/) to be loaded inside the tz_vmm.run run script at line below. 

       set boot_modules {core libc.lib.so ld.lib.so timer init tz_vmm linux}