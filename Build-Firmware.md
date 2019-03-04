# Introduction
EMC2-DP is a carrier board, compatible with different SoMs. The system described uses a TE0715-30 module, which has a Zynq Z7030 chip. 
In order to use this carrier board with FM191 (FMC module), a hardware design must be done, in order for the ARM processor to configure the programmable logic with the required packages that allow the user to interact with the UART ADCs, SPI DAC or different I/Os. 

This repository assumes the user has the corresponding license for Vivado 17.4, and installed Petalinux 17.4. 
The hardware design is automatically generated through .tcl commands in Vivado, the only required files are:
* .tcl script to generate the design
* The board files (TE0715-30-1C) 
* A custom IP (SPI_Buffering within IP_Repo) 
* The constraints file (.xdc)

In addition, "design_1_wrapper.hdf" is included as a backup to generate the kernel from it.

Also, if the user wants to generate a standalone test, with a BOOT.bin file, in the repository:
* SDK_Script file
* Firmware_FM191.c source code

NOTE: The host PC used to define these steps is using Ubuntu 18.04.

# Building the firmware and generating standalone tests

## Steps:

1. Create a folder wherever you want. For example: "/home/me/MyProject"
2. Extract in "/home/me/MyProject": "TE0715_30_1C", "FM191.tcl", "FM191.xdc" and "IP_Repo".
3. Copy the folder "TE0715_30_1C" into: <vivado_installation_path>/Xilinx/Vivado/2017.4/data/boards/board_files/
4. Open "FM191.tcl" in a text editor, and replace "\<path\>" for "/home/me/MyProject" (or your project's path) everywhere and save.
5. Open Vivado 17.4
6. Tools -> Run .tcl script -> browse FM191.tcl

This creates a project in "/home/me/MyProject", using the board files from Trenz you added. It generates the bitstream and exports the .hdf file too. They can be found at: 
+ \<project_path\>/\<project_name\>.runs/impl_1/\*.bit
+ \<project_path\>/\<project_name\>.sdk/\*.hdf

## Standalone tests:
1. `source <installationpath>/Xilinx/SDK/2017.4/settings64.sh`
2. `xsdk -batch`
3. `source \<project_path\>/SDK_Script.sh`

This generates a Hardware Platform project, FSBL project, App project, and a BOOT.bin file.

# Generating the kernel

## Steps:

1. Create a folder wherever you want.
2. Copy the generated .hdf file in it.
3. Assumming Petalinux is installed, and the current directory is the created previously: 
+ `petalinux-create --type project --template zynq --name FM191_kernel` 
+ `cd FM191_kernel && mv ../*.hdf .`
+ `petalinux-config --get-hw-description -p .`
+ Go to Subsystem AUTO Hardware Settings -> Advanced bootable images storage Settings -> boot image settings -> set "image storage media" option to "primary sd"
+ Go to Subsystem AUTO Hardware Settings -> Advanced bootable images storage Settings -> kernel image settings -> set "image storage media" option to "primary sd"
+ Go to Subsystem AUTO Hardware Settings -> Advanced bootable images storage Settings -> dtb image settings -> set "image storage media" option to "primary sd"
+ Go to Image Packaging Configurations and set "Root filesystem type" option to "SD card"
+ Save the configuration and exit
+ `petalinux-config -c kernel`

NOTE: if at this step, this error happens:

    INFO] bitbake virtual/kernel -c menuconfig
    ERROR:  OE-core's config sanity checker detected a potential misconfiguration.
    Either fix the cause of this error or at your own risk disable the checker (see sanity.conf).
    Following is the list of potential problems / advisories:
    You system needs to support the en_US.UTF-8 locale.

Solve it changing "petalinux_installation_path/components/yocto/source/arm/layers/core/meta/classes/sanity.bbclass" code, adding the "return" line below:
```
def sanity_check_locale(d):
"""
Currently bitbake switches locale to en_US.UTF-8 so check that this locale actually exists.
"""
return # disabled by user due to problems with Ubuntu/testing
import locale
try:
    locale.setlocale(locale.LC_ALL, "en_US.UTF-8")
except locale.Error:
    raise_sanity_error("You system needs to support the en_US.UTF-8 locale.", d)
```
+ Go to Device Drivers -> Userspace I/O drivers -> Userspace I/O platform driver with generic IRQ handling -> set it as \<*\> not \<M\> (pressing "Y")
+ Go to Device Drivers -> SPI support -> User mode SPI device driver support -> set it as \<*\> (pressing "Y")
+ Save the configuration and exit
+ Go to .../FM191_kernel/project-spec/meta-user/recipes-bsp/device-tree/files/ and modify the file "system-conf.dtsi", copying this content and save:

```
/include/ "system-conf.dtsi"
/ {
chosen{
 bootargs = "console=ttyPS0,115200 earlyprintk root=/dev/mmcblk1p2 rw rootwait uio_pdrv_genirq.of_id=generic-uio";
 };
};

&IOs {
 compatible = "generic-uio";
};

&C_LEDs {
 compatible = "generic-uio";
};

&M_LEDs {
 compatible = "generic-uio";
};

&spi0 {
 is-decoded-cs = <0>;
 num-cs = <1>;
 status = "okay";
 spidev@0x00 {
  compatible = "spidev";
  spi-max-frequency = <1000000>;
  reg = <0>;
 };
};

usb_phy0: phy0 {
 compatible = "ulpi-phy";
 #phy-cells = <0>;
 reg = <0xe0002000 0x1000>;
 view-port = <0x170>;
 drv-vbus;
};

&usb0 {
 status = "okay";
 dr_mode = "host";
 usb-phy = <&usb_phy0>;
}; 

```
+ Go to ./FM191_kernel/project-spec/meta-user/recipes-kernel/linux/linux-xlnx
+ Create the file "0001-spi-mod.patch" and copy the following inside:


```
From 01dffe11abd79b6813e157c47c7d9c0bb0d9fc17 Mon Sep 17 00:00:00 2001
From: OpenEmbedded <oe.patch@oe>
Date: Tue, 18 Sep 2018 11:56:55 +0100
Subject: [PATCH] spi mod

Signed-off-by: OpenEmbedded <oe.patch@oe>
---
 drivers/spi/spi-cadence.c | 6 +++++-
 drivers/spi/spidev.c      | 1 +
 2 files changed, 6 insertions(+), 1 deletion(-)

diff --git a/drivers/spi/spi-cadence.c b/drivers/spi/spi-cadence.c
index 2b1ab22da5db..e429d04698c2 100644
--- a/drivers/spi/spi-cadence.c
+++ b/drivers/spi/spi-cadence.c
@@ -58,6 +58,7 @@
 #define CDNS_SPI_CR_DEFAULT	(CDNS_SPI_CR_MSTREN | \
 					CDNS_SPI_CR_SSCTRL | \
 					CDNS_SPI_CR_SSFORCE | \
+					CDNS_SPI_CR_PERI_SEL| \
 					CDNS_SPI_CR_BAUD_DIV_4)
 
 /*
@@ -177,9 +178,9 @@ static void cdns_spi_chipselect(struct spi_device *spi, bool is_high)
 {
 	struct cdns_spi *xspi = spi_master_get_devdata(spi->master);
 	u32 ctrl_reg;
-
 	ctrl_reg = cdns_spi_read(xspi, CDNS_SPI_CR);
 
+
 	if (is_high) {
 		/* Deselect the slave */
 		ctrl_reg |= CDNS_SPI_CR_SSCTRL;
@@ -193,9 +194,12 @@ static void cdns_spi_chipselect(struct spi_device *spi, bool is_high)
 		else
 			ctrl_reg |= (spi->chip_select << CDNS_SPI_SS_SHIFT) &
 				     CDNS_SPI_CR_SSCTRL;
+
 	}
 
+	cdns_spi_write(xspi, CDNS_SPI_ER, CDNS_SPI_ER_DISABLE);
 	cdns_spi_write(xspi, CDNS_SPI_CR, ctrl_reg);
+	cdns_spi_write(xspi, CDNS_SPI_ER, CDNS_SPI_ER_ENABLE);
 }
 
 /**
diff --git a/drivers/spi/spidev.c b/drivers/spi/spidev.c
index 2e05046f866b..d780491b8013 100644
--- a/drivers/spi/spidev.c
+++ b/drivers/spi/spidev.c
@@ -696,6 +696,7 @@ static struct class *spidev_class;
 static const struct of_device_id spidev_dt_ids[] = {
 	{ .compatible = "rohm,dh2228fv" },
 	{ .compatible = "lineartechnology,ltc2488" },
+	{ .compatible = "spidev" },
 	{},
 };
 MODULE_DEVICE_TABLE(of, spidev_dt_ids);
-- 
2.17.1

```
+ Go to ./FM191_kernel/Projects/FM191_2/plnx_FM191/project-spec/meta-user/recipes-kernel/linux
+ Edit the file linux-xlnx_%.bbappend by adding the file you just created:

```
SRC_URI += "file://user_2018-08-29-12-34-00.cfg \
            file://0001-spi-mod.patch \
            "

FILESEXTRAPATHS_prepend := "${THISDIR}/${PN}:"
```

+ `petalinux-build`
+ `petalinux-package --boot --format BIN --fsbl ./images/linux/zynq_fsbl.elf --fpga ./images/linux/design_1_wrapper.bit --u-boot`

# Preparing SD Card

## Steps:

1. `sudo gparted` 
+ If gparted is not installed: `sudo apt-get install gparted`
2. Connect the SD card to the PC using an SD card reader.  
3. Select the SD card in gparted. Please, make sure it's the SD card, otherwise you can do irreversible damage and lose your files.
4. Make sure it's unmounted (you can right click on any partition of the SD card and select "unmount"), and delete the partition of the SD card so that it displays "unallocated".
5. Right click the unallocated space and create a new partition (clicking on "new"):
+ Free Space Proceeding (MiB): 4
+ New Size (MiB) : 512
+ Free space following (MiB): it will automatically select the rest
+ Align to: MiB
+ Create as: Primary Partition
+ Filesystem : fat32
+ Label : BOOT
6. Click on "Add"
7. Right click the remaining unallocated space and click on "new":
+ Free Space Proceeding (MiB): 0
+ New size (MiB) : it automatically shows the full size
+ Free Space Following(MiB): 0
+ Align to: MiB
+ Create as: Primary Partition
+ Filesystem : ext4
+ Label : rootfs
8. Click on "Add"
9. Apply all operations to create the partitions (Edit -> Apply All Operations). Click on "Apply" when asked if you are sure. Click on "Close" when it finishes.
10. Close gparted

## Final steps previous to test on the board: 

11. If you want to run Linux on the board: (Assumming the SD card is mounted at /media/)
+ `cd <path_to_Petalinux_project>/FM191_kernel`
+ `sudo cp ./images/linux/BOOT.BIN /media/BOOT`  
+ `sudo cp ./images/linux/image.ub /media/BOOT`  
+ `sudo cp ./images/linux/system.dtb /media/BOOT`  
+ `sudo cp ./images/linux/rootfs.tar.gz /media/rootfs`  
+ `sudo chown root:root /media/rootfs`
+ `sudo chmod 755 /media/rootfs`
+ `cd /media/rootfs`
+ `sudo tar -xvzf ./rootfs.tar.gz`
+ Insert the SD card in the board, and when it boots, User="root", Password="root".
12. If you want to run Ubuntu Zynq on the board: (Assumming the SD card is mounted at /media/)
+ `cd <path_to_Petalinux_project>/FM191_kernel`
+ `sudo cp ./images/linux/BOOT.BIN /media/BOOT` 
+ `sudo cp ./images/linux/image.ub /media/BOOT` 
+ `sudo cp ./images/linux/system.dtb /media/BOOT` 
+ Download Ubuntu 16.04 rootfs for ARM: `wget -c https://rcn-ee.com/rootfs/eewiki/minfs/ubuntu-16.04.2-minimal-armhf-2017-06-18.tar.xz` (This fetches the file in your current directory)
+ `tar xf ubuntu-16.04.2-minimal-armhf-2017-06-18.tar.xz`
+ Assumming that /media/rootfs is where the SD card is mounted, and it's empty: `sudo tar xfvp ./*-*-*-armhf-*/armhf-rootfs-*.tar -C /media/rootfs/ && sync && sudo chown root:root /media/rootfs/ && sudo chmod 755 /media/rootfs/` 
+ Insert the SD card in the board, and when it boots, User="ubuntu", Password="temppwd".


[Return home](https://github.com/SundanceMultiprocessorTechnology/VCS-1/wiki/Home)