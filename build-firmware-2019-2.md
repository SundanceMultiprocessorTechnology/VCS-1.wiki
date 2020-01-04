# Generating the kernel - Petalinux 2019-2

## Setup Environmental variables
Step 1: 
```
$ export PETA_PROJ_HOME="/Petalinux/Builds/$XILINX_VER"
$ export VITIS_PROJ_HOME="$HOME/vitis_workspace"
$ export VIVADO_PROJ_HOME="$HOME/Development/Xilinx/Builds/$XILINX_VER"
$ export XILINX="$HOME/Xilinx"
$ export SRC_VIVADO="$XILINX/Vivado/$XILINX_VER/settings64.sh"
$ export SRC_VITIS="$XILINX/Vitis/$XILINX_VER/settings64.sh"
$ export SRC_PETA="/Petalinux/$XILINX_VER/settings.sh"
```
Assumptions:
* Vivado installation folder `$HOME/Xilinx`
* Petalinux is installed in `/Petalinux`
* Vitis workspace `$HOME/vitis_workspace`
* Vivado buiklds `$HOME/Development/Xilinx/Builds/$XILINX_VER`
* Petalinux builds `/Petalinux/Builds/$XILINX_VER`

## Create project from template:
Step 2: 

```
$ cd $PETALINUX_PROJECT_HOME
$ petalinux-create -t project -n VCS-1 --template zynqMP
$ petalinux-config --get-hw-description=$VIVADO_PROJ_HOME/VCS-1/
```

**NOTE** The _hdf_ file has been replaced by the _xsa_ file since **Vivado 2019.2**
Assumptions:
* The hardware project has been created successfully in folder `$VIVADO_PROJ_HOME/VCS-1/`

**Configure boot files**
> config System -> Image Packaging Configuration -> (X) EXT (SD/eMMC/QSPI/SATA/USB)

Save and exit

**Configure kernel**


