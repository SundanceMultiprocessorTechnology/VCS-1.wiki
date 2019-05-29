
# Requirements

 ## Hardware and SDSoC Design:

* Follow the [Build Firmware Page](https://github.com/SundanceMultiprocessorTechnology/VCS-1/wiki/Build-Firmware) to build the complete petalinux solution for the board.
* For details on creating a software component for an SDSoC platform please refer to Creating the Linux Platform please follow [Linux Software Platform for ZU4CG module in SDX 2018.3](https://github.com/SundanceMultiprocessorTechnology/VCS-1/wiki/Linux-Software-Platform-for-ZU4CG-module-in-SDX-2018.3)

 ## Software
* Xilinx Vivado 2018.3
* Xilinx SDK 2018.3
* Xilinx SDX 2018.3
* Petalinux 2018.3
* XfopenCV master folder from [xfopencv](https://github.com/Xilinx/xfopencv). Extract or clone this folder.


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
8. Build  the Boot.Bin file with the following command you have to cd to the /image/linux folder in the petalinux project 
   * petalinux-package --boot --format BIN --fsbl ./images/linux/fsbl.elf --fpga ./images/linux/system.bit --u-boot 
   --pmufw ./images/linux/pmufw.elf
9. Once the petalinux project is build create a new folder this folder will be your linux SDSoC platform folder. Copy the files from the petalinux project in the images/linux folder onto the new folder copy the all the files into a subfolder of the new folder name this folder boot. So for example if the name of the new SDSoC platform project is 
           zu4cg_sdsoc 
            --- Boot  folder holding files from petalinux images/linux folder.
            --- Image folder holding only image.ub file from petalinux images/linux folder.
10. In the boot folder please replace the zynqMP_fsbl.elf file with the one created in step 4.
11. Make a new file in boot folder called linux.bif open it and copy and save the following to this file
the_ROM_image:

`{`

`[fsbl_config] a53_x64`

`[bootloader] <sysconfig1/boot/zynqmp_fsbl.elf>`

`[pmufw_image] <sysconfig1/boot/pmufw.elf>`

`[destination_device=pl] <bitstream>`

`[destination_cpu=a53-0, exception_level=el-3, trustzone] <sysconfig1/boot/bl31.elf>`

`[destination_cpu=a53-0, exception_level=el-2] <sysconfig1/boot/u-boot.elf>`

`}`

close the file.

12. Copy the DSA file created in step 3 to the top zu4cg_SDSoC folder.
13. Now follow the steps listed in [Linux Software Platform for ZU4CG module in SDX 2018.3](https://github.com/SundanceMultiprocessorTechnology/VCS-1/wiki/Linux-Software-Platform-for-ZU4CG-module-in-SDX-2018.3) to create the software platform for SDSoC.
14. The created platform is in the subfolder output/export and platform_1 or whatever one has named the platform should be here.
15. Under zu4cg_SDSoC/boot there will be a rootfs.tar.gz file extract the file. 
16. Open Xilinx SDx to create an  application project on the linux SDSoc platform just created.
17. In the SDX environment select new - application project and when the GUI window asks for which platform please click the add new platform or + button on to and add the custom platform in the zu4cg_SDSoC/output/export folder, point to the folder containing the platform so in the case of this example the platform_1 folder.

18. Click next THIS IS AN IMPORTANT STEP in this window SDx ask if one  needs to point to a default rootfs folder and we need to specify this for the xfopencv example to run. Please point to the folder extracted in step 15. 

19. Click next and choose an empty application project click finish.
20. If one has not yet downloaded the xfopencv library please do by clicking on Xilinx toolbar menu and choosing SDx libraries and then downloading the xfopencv library.
21. If the library is already present please go ahead and add it to the project by clicking on Xilinx menu and selecting SDx libraries option and adding xfopencv to the present project.
22. Before building the example one needs to set up the build environment. In the project Navigation folder left click on the project name and select c/c++ build settings. In the window select the Directories category under the SDSCC compiler setting and click the green + button and select workspace in the opened window. Now please select the libs/xfopencv/include under the project name. Add it.
23. Do the same for SDS++ Compiler Directories settings and the SDS++ Linker Libraries search path.
24. Now from the [xfopencv](https://github.com/Xilinx/xfopencv) example folder one can run any example, here we will run the colour detect exercise.
25. Select the add sources under the present project in SDX and go to the colour detect example in the xfopencv/examples/colordetect and add all files except the make and *.json files to the project also add the im0.jpg file from the data folder to the project.
26. Add the xfopencv functions for hardware acceleration in the project navigation and inthe present project click on libs/xfopenc/include/imageproc folder go to XF_Colourthresholding.hpp function click it and further click on the option xf here left click on the xF_InRange function and select toggle hw/sw.
28. Do the same for xf_dilate, xf_erode and xf_RGB2HSV function.
29. Please select active build configration as release and build the project.
30. Once the project is build without errors copy the contents of _sds/sd_card folder to your sd_card BOOT folder which can be created by following the steps in [Build Firmware Page](https://github.com/SundanceMultiprocessorTechnology/VCS-1/wiki/Build-Firmware).
31. The rootfs is made on the rootfs folder again following steps in above mentioned page.
32. One last thing is to copy a file libsds_lib.so from /Xilinx/SDx/2018.3/target/aarch64-linux/lib to /rootfs/usr/lib
33. Take the SDcard and plug it into VCS-1 and turn the system on in a serial terminal like putty open a link with the board on ttyUSB0 and speed 115200 when the prompt comes up the password is root.
34. Mount the BOOT folder to /mnt folder and open it then run the program by typing ./colour_detect.elf im0.jpg.
35. Once it is finished unmount the Boot folder and shutdown the system.
36. Plug the sdcard out and in a pc open the SDCARD boot folder one will see the images created by opencv and the other one should be created by xfopencv. 

