# Build PYNQ For VCS-1

## Preparing the Environment
1. Clone the PYNQ Repositiory

* `git clone https://github.com/Xilinx/PYNQ.git`

2. Download and Install VirtualBox and Vagrant

* `sudo apt install virtualbox && sudo apt install vagrant`

3. Navigate to the root

* `cd <PYNQ repository>`

4. prepare the VM using the following command. This step will prepare a Ubuntu VM called pynq_vm on your Virtual Box.



* `vagrant up`

(optionally) To restart the VM without losing the shared folder, in your terminal, run:

* `vagrant reload`



## Prepare Specification Folder 
1. Create the board folder `<BOARD> = Specific board i.e FM191B_4CG`

* `mkdir <PYNQ repository>/boards/<BOARD>`

2. Create the Board Specification File `<BOARD>.spec`

```
ARCH_${BOARD} := arm
BSP_${BOARD} := <BOARD>.bsp
BITSTREAM_${BOARD} := <BOARD>.bit
```






