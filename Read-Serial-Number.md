**Instruction to read the FM191 serial number.**

1- Requirements
================
* EMC2 + TE0820 + FM191 with power supply
* Micro SD card of minimum 8GB 
* USB cable
* serial terminal like Teraterm, Putty ...

2- Reading the EEPROM
======================
* Connect the USB cable from the EMC2 micro USB to the test PC
* Copy the file BOOT.BIN to the micro SD card
* Insert the micro SD card in the micro SD slot of the EMC2
* Power up the system.
* Open Putty with serial, speed 115200, COMx (look in hardware manager to know which comport is active)
* Reset the EMC2
* You should see the program running in the terminal windows

```
Xilinx Zynq MP First Stage Boot Loader
Release 2017.4   Oct 10 2018  -  11:06:41
PMU Firmware 2017.4     Oct 10 2018   11:03:43
################################################
##############  FM191 serial number ############
################################################

        The FM191 serial number is 14479

The program has been terminated
```

[Return home](https://github.com/SundanceMultiprocessorTechnology/VCS-1/wiki/Home)