# BIOS:
- change how the system finds hardware 
- define what device the BIOS should use to start the operating system.
## Limitation:
can only read 1 sector of data from hard drive to memory to run.
not enough space.

Solution:
splitting the boot process in half:
 run the bootloader which initialize hardware to find and run the full os. BIOS can locate bootloaders in hard drives, USBs, CDs, ISOs, network servers...
  The MBR(master boot record) determines which partition on which drive the boot loader is loaded from. MBR is in the first sector on the first drive partition. 

The bootloader points to the location of the actual OS kernel file or another bootloader which could point to load multiple os (chainloading).

