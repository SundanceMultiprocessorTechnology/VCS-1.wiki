# Generation of the kernel - Petalinux 2019-2

## Setup environment
### Step 1: Export environmental variables
```
$ export PETA_PROJ_HOME="/Petalinux/Builds/$XILINX_VER"
$ export VITIS_PROJ_HOME="$HOME/vitis_workspace"
$ export VIVADO_PROJ_HOME="$HOME/Development/Xilinx/Builds/$XILINX_VER"
$ export XILINX="$HOME/Xilinx"
$ export SRC_VIVADO="$XILINX/Vivado/$XILINX_VER/settings64.sh"
$ export SRC_VITIS="$XILINX/Vitis/$XILINX_VER/settings64.sh"
$ export SRC_PETA="/Petalinux/$XILINX_VER/settings.sh"
```
## Step 1: set up file system
```
$ mkdir $HOME/vcs1
$ mkdir $HOME/vcs1/pfm/
$ mkdir $HOME/vcs1/linux_files/
$ mkdir $HOME/vcs1/linux_files/boot/
$ cd $HOME/vcs1/
$ petalinux-create -t project --template zynqMP -n vcs1-petalinux

```
## Step 2 Copy .xsa file
***$VCS1_REPO = location of VCS-1 Repository ***

```

$ sudo cp $VCS1_REPO/Hardware/Xilinx/Petalinux/2019.2/ $HOME/vcs1/vcs1-petalinux/
$ petalinux-config --get-hw-description=./

```
> Subsystem AUTO Hardware Settings -> Advanced bootable images storage Settings -> boot image settings -> image storage media -> primary SD

> Subsystem AUTO Hardware Settings -> Advanced bootable images storage Settings -> dtb image settings -> image storage media -> from boot image

> Image Packaging Configurations -> Root filesystem type -> SD card
## Step 3 Configure petalinux Kernel

> Follow steps for 19.1 in: https://github.com/SundanceMultiprocessorTechnology/VCS-1/wiki/Build-Firmware

> Edit file: ./project-spec/meta-user/conf/user-rootfsconfig
Add the following lines:

```
CONFIG_xrt
CONFIG_xrt-dev
CONFIG_zocl
CONFIG_opencl-clhpp-dev
CONFIG_opencl-headers-dev
CONFIG_packagegroup-petalinux-opencv
```
> Edit file: ./project-spec/meta-user/recipes-bsp/device-tree/files/system-user.dts

```
/include/ "system-conf.dtsi"
/ {
chosen{
 bootargs = "earlycon clk_ignore_unused console=ttyPS0,115200 earlyprintk root=/dev/mmcblk1p2 rw rootwait uio_pdrv_genirq.of_id=generic-uio";
// If booting from the filesystem on SATA drive change root= in bootargs, ie root=/dev/sda1
 };

 memory {    // Reduce memory for framebuffers
        device_type = "memory";
        //reg = <0x0 0x0 0x0 0x3FC00000>;  // Reduce memory for 1GB assembly variant
        reg = <0x0 0x0 0x0 0x7FC00000>;  // Reduce memory for 2GB assembly variant
    };


    //framebuffer0: framebuffer@0x3FC00000 {      // HDMI out for 1GB assembly variant
    framebuffer0: framebuffer@0x7FC00000 {      // HDMI out for 2GB assembly variant
        compatible = "simple-framebuffer";
        //reg = <0x0 0x3FC00000 0x0 (1280 * 720 * 4)>;    // 720p for 1GB assembly variant
        reg = <0x0 0x7FC00000 0x0 (1280 * 720 * 4)>;    // 720p for 2GB assembly variant
        width = <1280>;                         // 720p
        height = <720>;                         // 720p
        stride = <(1280 * 4)>;                  // 720p
        format = "a8b8g8r8";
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

&usb0 {
  status = "okay";
};

&sata {
  status = "okay";
};

&dwc3_0 {
    status = "okay";
    dr_mode = "host";
};

&sdhci1 {
 disable-wp;
 no-1-8-v;
};

&smmu {
  status ="okay";
};

&FMC_I2C {
  m24c04@50 {
  compatible = "at,24c04"; 
  reg = <0x50>;
 };
};

&fclk0 {
  status = "okay";
};

&fclk1 {
  status = "okay";
};

&i2c1 {
 status = "okay";
 adv7511@39 {
  compatible = "adi,adv7511"; 
  reg = <0x39>;

 adi,input-depth = <8>;
 adi,input-colorspace = "yuv422";
 adi,input-clock = "1x";
 adi,input-style = <1>;
 adi,input-justification = "evenly";

};
};

/* ETH PHY */
&gem0 {
  status = "disabled";
};

&gem1 {
  status = "disabled";
};

&gem2 {
  status = "disabled";
};

&gem3 {
  status = "okay";
  //reg = <0x0 0xff0e0000 0x0 0x1000>;
  //clock-names = "pclk", "hclk", "tx_clk", "rx_clk";
  //clocks = <0x3 0x1f 0x3 0x34 0x3 0x30 0x3 0x34>;
  phy-mode = "rgmii-id";
  phy-handle = <&ethPhy>;
  ethPhy:phy@1{
    reg = <0x1>;
    ti,rx-internal-delay = <0x8>;
    ti,tx-internal-delay = <0xa>;
    ti,fifo-depth = <0x1>;
    ti,rxctrl-strap-worka;
    marvell,reg-init = <3 16 0xff00 0x12 3 17 0xfff0 0x00>;
  };

};

&v_tpg_0 {
 status = "disabled";
};

&axi_vdma_0 {
 status = "disabled";
};

&v_tc_0 {
 status = "disabled";
};
&amba {
   zyxclmm_drm {
     compatible = "xlnx,zocl";
     status = "okay";
     reg = <0x0 0xA0000000 0x0 0x10000>;
   };
 };


```

## Step 4 Configure Linux Rootfs:
`$ petalinux-config -c rootfs`

> select the following packages in user packages:
```
opencl-hpp-dev
opencl-headers-dev
packagegroup-petalinux-opencv
xrt
xrt-dev
zocl
```
## Step 5 Build Petalinux:

` $ petalinux-build`


## Step 6 Build SDK:

```
$ cd images/linux
$ petalinux-build --sdk
& ./sdk.sh $HOME/vcs1/linux_files/
```
## Step 7 Copy the Following files:

```
$ sudo cp image.ub zynqmp_fsbl.elf pmufw.elf bl31.elf u-boot.elf $HOME/vcs1/linux_files/boot/
```

## Step 8 create the linux.bif file:

`$ sudo nano $HOME/vcs1/linux_files/boot/linux.bif`
> Copy the following:
```
/* linux */
the_ROM_image:
{
  [fsbl_config] a53_x64
  [bootloader] <zynqmp_fsbl.elf>
  [pmufw_image] <pmufw.elf>
  [destination_device=pl] <bitstream> 
  [destination_cpu=a53-0, exception_level=el-3, trustzone] <bl31.elf>
  [destination_cpu=a53-0, exception_level=el-2] <u-boot.elf>
}
```

## Step 9 create platform on vitis:

> run Vitis

> File > New > platform Project...

>Project name: VCS1

> Create from Hardware Specification

> XSA file: $VCS1_REPO/Hardware/Xilinx/Petalinux/2019.2/vcs1.xsa 

> set Operating system to linux ... then click finish

## Step 10: set vitis variables:

> go to "linux on psu_cortex53"

> Bif File: $HOME/vcs1/linux_files/boot/linux.bif

> Boot Components Directory: $HOME/vcs1/linux_files/boot/

> Linux Image Directory: $HOME/vcs1/linux_files/boot/

> Sysroot Directory: $HOME/vcs1/linux_files/sysroots/aarch64-xilinx-linux

### Step 11 Build Platform:

> Click the hammer button in the top left hand corner "Build 'configuration' for project 'VCS1'










