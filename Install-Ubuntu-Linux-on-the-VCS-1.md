# Installing Ubuntu on the VCS-1 (EMC2-Zynq) Using PetaLinux
Tutorial adapted from the original post by [Chathura Niroshan](https://medium.com/@chathura.abeyrathne.lk) and retrieved from [here](https://medium.com/developments-and-implementations-on-zynq-7000-ap/install-ubuntu-16-04-lts-on-zynq-zc702-using-petalinux-2016-4-e1da902eaff7) 

## Introduction to PetaLinux

PetaLinux is a toolchain provided by Xilinx to generate Linux kernel images, root file systems and kernel modules for ZYNQ like embedded systems with programmable hardware(for different hardware designs in the FPGA section).

Using PetaLinux toolchain, we can easily build kernel and modules for ZYNQ PS without using separate cross-compilation tools. One disadvantage of using PetaLinux is, each PetaLinux version comes with the specific Linux kernel version. For example, PetaLinux 2016.4 comes with a default kernel version of 4.6.0. But there is a method provided by Xilinx to change the default kernel version used by Petalinux.

_Note: PetaLinux tool can generate U-Boot files, First Stage Boot Loader(FSBL) and BOOT.BIN for a specific hardware design. Same things can be done using Xilinx SDK._

Sundance Multiprocessor Technology, Ltd. (c) 2018 All rights reserved

## Prerequisites
* PC running Ubuntu 16.04.03 64bits LTS (or later).
* SD card ( 8 GB or bigger)
* SD card reader
* Sundance's EMC2 populated with a Zynq 7 Series or Zynq UltraScale+ Series.
* PC running Vivado 2014.4 or later installed

## Step 1: Install PetaLinux 2016.4

Clink in the following [link](https://www.xilinx.com/support/download/index.html/content/xilinx/en/downloadNav/embedded-design-tools/2016-4.html) and download the PetaLinux 2016.4 (or later) installer. You will asked to create a Xilinx account if you haven’t already.

Follow the installation instructions for Petalinux 2016.4 which is included in its reference guide provided by Xilinx.

Sundance also recomends to download and follow the [PetaLinux 2016.4 Reference Guide](https://www.xilinx.com/support/documentation/sw_manuals/xilinx2016_4/ug1144-petalinux-tools-reference-guide.pdf) and 
[PetaLinux 2016.4 Workflow Tutorial](https://www.xilinx.com/support/documentation/sw_manuals/xilinx2016_4/ug1156-petalinux-tools-workflow-tutorial.pdf) provided by Xilinx, it will be used as a reference to the latter part of the article.

## Step 2 : Prepare SD card for booting Linux

This can be easily done with gparted application for Linux. In Ubuntu, open a terminal and type following command to start gparted.
```
sudo gparted
```
If gparted is not installed, you can install it using the following command.
```
sudo apt install gparted
````
* Connect the SD card to the PC using SD card reader and start gparted using above command. Follow the steps below to prepare the SD card.

* Select the SD card in gparted

* Make sure it is unmounted and delete the partition of the SD card so that it displays ‘unallocated’ in gparted

* Right click the unallocated space and create a new partition with following settings, Free Space Proceeding (MiB): 4, New Size (MiB) : 512, File System : FAT32, Label : BOOT. Don’t change other settings and click Add to finish.

* Right click the remaining unallocated space and create a new partition with following settings, Free Space Proceeding (MiB): 0, Free Space Following(MiB): 0, File System : ext4, Label : rootfs. Don’t change other settings and click Add to finish.

* Apply all changes to create the partitions.

## Step 3 : Create the Hardware Design

In this step We will use the most basic hardware design that the Linux can be booted in. There are also few hardware requirements for running Linux in Zynq-7000, according to the PetaLinux Workflow Tutorial I mentioned earlier. Those requirements are listed below,

1. At least one Triple Timer Counter(TTC)
2. External Memory controller with at least 32 MB of memory
3. UART for serial console
4. Optional : Non-volatile memory (QSPI Flash, SD/MMC)
5. Optional : Ethernet (Required for Network access)

Create the basic hardware design with required components in following steps.
* Open Vivado and create a new RTL project for EMC2 board.
* Click ‘Create Block Design’ from the ‘Project Manager’ window
* Add ‘ZYNQ7 Processing System’ IP from the ‘Add IP’ window
* Connect FCLK_CLK0 output pin to M_AXI_GP0_ACLK input pin of ‘ZYNQ7 Processing System’ IP, after connecting it will be like the following figure.

**INSERT PICTURE**

* Click ‘Run Block Automation’ from the designer assistance, after that it will look like the following.

**INSERT PICTURE**

_**Note** : Running block automation adds the presets of the board to the design and usually it automatically sets all features required to run Linux on ZYNQ PS. But to make sure, we will check those features in the next step._

* Double click the ZYNQ PS IP to open the Re-customize IP window and select Peripheral I/O Pins tab. Then check the configuration with the following figure.

**INSERT PICTURE**

* After confirming the configuration, click OK to close the window
* Right click the block design file, as in the following figure, and select ‘Create HDL Wrapper’. Tick “Let Vivado manage wrapper and auto-update” and click ok.

**INSERT PICTURE**

* Synthesize the design and generate the bit stream
* After bit stream is generated, go to File > Export > Export Hardware, tick Include bitstream and click OK.

From the above step, hardware description file(.hdf) of the created design, will be saved in the <project_name>.sdk folder in the project directory. Remember this directory, it will be needed for the next step.

_**Note:** For the next step, above <project_name>.sdk folder must be in the same operating system as the one you installed PetaLinux. If you have done above step in a different operating system, simply copy the folder to the relevant operating system._

### Step 4 : Generating kernel images for the designed hardware using PetaLinux

Open a terminal in the Linux OS that you installed PetaLinux and go to the directory that you want to create the PetaLinux project. I will name my PetaLinux project as ‘test_boot’.

* Create the project ‘test_boot’ and enter the ‘test_boot’ folder
```
petalinux-create --type project --template zynq --name test_boot
cd test_boot
```
* If the previously generated .hdf file is at “/home/user/basic/basic.sdk/” directory,
```
petalinux-config --get-hw-description=/home/user/basic/basic.sdk/
```
* Execute the following command to configure the project
```
petalinux-config
```
This will pop-up a window(shown in the following figure) to configure the project. There are few things that needs to be configured, in this window, in order to point the kernel to a custom root file system.

**INSERT PICTURE**

* Go to Subsystem AUTO Hardware Settings -> Advanced bootable images storage Settings -> boot image settings and set ‘image storage media’ option to ‘primary sd’
* Go to Subsystem AUTO Hardware Settings -> Advanced bootable images storage Settings -> kernel image settings and set ‘image storage media’ option to ‘primary sd’
* Go to Subsystem AUTO Hardware Settings -> Advanced bootable images storage Settings -> dtb image settings and set ‘image storage media’ option to ‘primary sd’
* Go to Image Packaging Configurations and set ‘Root filesystem type’ option to ‘SD card’

Select Exit and save the new configuration.

* Run the following command to build the project and generate boot files
```
petalinux-build
```
* After project is successfully built, run the following command to generate the BOOT.BIN file. (This is a single line command)
```
petalinux-package --boot --format BIN --fsbl ./images/linux/zynq_fsbl.elf --fpga ./images/linux/download.bit --u-boot
```
_**Note:** In the above command, I have used the name ‘download.bit’ as the bit file name. Change the command according to your file name._

### Step 5 : Downloading Ubuntu 16.04 LTS Root File System for Zynq

_**Important:** The User also can download and install Debian 9.2, which is lightweight compared to Ubuntu (I actually prefer Debian), using the following link (See the following reference link for more information): https://rcn-ee.com/rootfs/eewiki/minfs/debian-9.2-minimal-armhf-2017-10-07.tar.xz_

Download the Ubuntu 16.04 rootfs using the following command. (Reference : https://eewiki.net/display/linuxonarm/Zynq-7000)
```
wget -c https://rcn-ee.com/rootfs/eewiki/minfs/ubuntu-16.04.2-minimal-armhf-2017-06-18.tar.xz
```
To verify the downloaded file, execute following two commands on the downloaded location
```
sha256sum ubuntu-16.04.2-minimal-armhf-2017-06-18.tar.xz
```
ffaf4c1ad3cace3a5ca841cbe97a84ab5e6a4d2a695ba620a0b4b3f3f7dcc01b  
ubuntu-16.04.2-minimal-armhf-2017-06-18.tar.xz

After verifying, extract the contents using following command
```
tar xf ubuntu-16.04.2-minimal-armhf-2017-06-18.tar.xz
```
If the rootfs partition of the SD card is mounted at /media/rootfs, execute the following command to untar the Ubuntu root file system and copy it to rootfs partition and setting the permission.
```
sudo tar xfvp ./*-*-*-armhf-*/armhf-rootfs-*.tar -C /media/rootfs/
sync
sudo chown root:root /media/rootfs/
sudo chmod 755 /media/rootfs/
```

### Booting Linux on EMC2

Connect the prepared SD card to the PC and copy the contents of the “<petalinux_project_directory>/images/linux/” directory to the BOOT partition of the SD card

* From the Petalinux project directory, run the following command to copy the kernel boot files to BOOT partition (If BOOT partition is mounted at /media/BOOT)
```
sudo cp ./images/linux/* /media/BOOT/
```
Connect the mini-USB cable(comes with the board) to the UART port of the board and to your PC
Setup a serial terminal application in you PC (putty in Linux, OSX and Windows) and Power on the board.
If all the things were successful, you will see Ubuntu booting up on the EMC2 board, default username is ubuntu and the password is temppwd

All done, Enjoy Ubuntu on ZYNQ!

[Sundance Multiprocessor Technology](http://www.sundance.com), Ltd. (c) 2018 All rights reserved

