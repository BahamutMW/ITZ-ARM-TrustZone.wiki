### Steps:

1. Add a system call number in the linux.
	
path : /arch/arm/include/asm/unistd.h

e.g. :

	#define __NR_my_smc     (__NR_SYSCALL_BASE+366 )

2. Make an entry to calls.S with path given below
	
path: /arch/arm/kernel/calls.S

e.g. :
  	 
       CALL(sys_my_smc) (the position has to be same as the system call number i.e., 366)
 	
Note: This file will be automatically added to entry-common.S as the file entry-common.S include.

3.

i. Create a directory in the kernel source directory.
	
     # mkdir my_smc

ii. Change into this directory

	 # cd my_smc

iii. Create a “my_smc.c” file in this folder and add the definition of the system call to it as given below (you can use any text editor).

	# gedit my_smc.c

Add the following code for a basic call to change worlds:

       #include<linux/kernel.h>
       #include<linux/syscalls.h>
       #include <asm/system.h>
       #include <linux/linkage.h>

       asmlinkage long sys_my_smc(void)
       {
              asm volatile("mov r0, #3       \n"
		            "dsb             \n"
		            "dmb             \n"
		            "smc   #0        \n" ::: "r0");  

           return 0;
       }

iv. Create a “Makefile” in the my_smc folder and add the given line to it.

	# gedit Makefile

Add the following line to it:

	obj-y := my_smc.o

This is to ensure that the my_smc.c file is compiled and included in the kernel source code.

v.  Add the call directory to the kernel’s Makefile
Change back into the linux folder and open Makefile
	
        # gedit Makefile

Goto line which says  

        :- core-y       := usr/

 and add the call folder.
			
        :- core-y       := usr/  my_smc/
	

4.Register the function with the prototype.
	
path: /include/linux/syscall.h

Add the following line:

       asmlinkage long sys_my_smc();