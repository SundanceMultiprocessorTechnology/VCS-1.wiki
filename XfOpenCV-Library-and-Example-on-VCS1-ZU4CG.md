
# Requirements

 ## Hardware and SDSoC Design:

* Follow the [Build Firmware Page](https://github.com/SundanceMultiprocessorTechnology/VCS-1/wiki/Build-Firmware) to build the complete petalinux solution for the board.
* For details on creating a software component for an SDSoC platform please refer to Creating the Linux Platform please follow [Linux Software Platform for ZU4CG module in SDX 2018.3](https://github.com/SundanceMultiprocessorTechnology/VCS-1/wiki/Linux-Software-Platform-for-ZU4CG-module-in-SDX-2018.3)

 ## Software
* Xilinx Vivado 2018.3
* Xilinx SDK 2018.3
* Xilinx SDX 2018.3
* Petalinux 2018.3


# **Steps To Run The XfOpenCV Library:**

1. After running the appropriate  tcl script for the hardware one needs from the [Build Firmware Page](https://github.com/SundanceMultiprocessorTechnology/VCS-1/wiki/Build-Firmware). In this wiki a project has been build for ZU4CG.
2. Once the hardware is built from the tcl script in Vivado, build the DSA file to produce a hardware platform of ZU4CG for SDSoC following the steps listed here [Creating the Platform Hardware Component or DSA File](https://github.com/SundanceMultiprocessorTechnology/VCS-1/wiki/Creating-the-Platform-Hardware-Component-or-DSA-File).
3. Once the DSA file is created export the bit file and hardware to the SDK and launch the SDK from Vivado.
4. In Xilinx SDK create a zynqMP_Fsbl project and produce a zynqMP_fsbl.elf file. This file will be used to create the boot image with petalinux.
5. Now go back to the [Build Firmware Page](https://github.com/SundanceMultiprocessorTechnology/VCS-1/wiki/Build-Firmware) and follow the steps to create a petalinux project but the one difference would be using your DSA file rather than the HDF file to create the petalinux project.
6. Besides all the steps provided in the above mentioned BUILD FIRMWARE page a few more steps are needed before running the petalinux-build command they are detailed as follows:

     ###  Additional configuration for the kernel with petalinux-config -c kernel command as following
      * Enable staging drivers:
        *  Device Drivers → Staging drivers (ON)
      * Enable APF management driver:
        *  Device Drivers → Staging drivers → Xilinx APF Accelerator driver(ON)
      * Enable APF DMA driver:
        *  Device Drivers → Staging drivers → Xilinx APF Accelerator driver → Xilinx APF DMAengines support (ON)

      ### Configure petalinux rootfs:petalinux-config -p <petalinux_project> \-c rootfs
       * Add stdc++ libs:• Filesystem Packages → misc → gcc-runtime → libstdc++ (ON)

      ### Add device tree fragment for APF driver. 
      * At the bottom of <>/project-spec/meta-user/recipes-bsp/device-tree/files/system-user.dtsi, add the 
       following entry:
        /{ xlnk { compatible = "xlnx,xlnk-1.0"; };};
       
          note: The above info is available on Page 85 of [Xilinx UG1146 v 2018.3](https://www.xilinx.com/support/documentation/sw_manuals/xilinx2018_3/ug1146-sdsoc-platform-development.pdf) 
   
      ### The last thing is needed is to select OPENCV library to be compiled in the rootfs.
        Configure petalinux rootfs:petalinux-config -p <petalinux_project> \-c rootfs
       * Add opencv lib:• Filesystem Packages → libs → opencv → opencv (ON) opencv-dbg(on) opencv-dev(on) 
         opencv- apps(on) opencv-samples(on)
   
7. Build the PetaLinux image  with petalinux-build
         