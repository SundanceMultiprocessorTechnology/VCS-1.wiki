# Device Software Archive

# DSA file Creation
Open the platform that you need to create the DSA handoff file for and run the following script 

`open_bd_design {<project_directory>/FM191_ZU4CG.srcs/sources_1/bd/design_1/design_1.bd}
set_property pfm_name {sundance:lib:zu4cg:1.0} [get_files {/home/fatima/work/ZU4CG_HDMI/VCS-1_FM191-ZU4CG_HDMI_FW.xpr/FM191_ZU4CG/FM191_ZU4CG.srcs/sources_1/bd/design_1/design_1.bd}]

set_property dsa.vendor {sundance} [current_project]
set_property dsa.board_id {lib} [current_project]
set_property dsa.version {1.0} [current_project]
set_property PFM.CLOCK {pl_clk0 {id "2" is_default "true" proc_sys_reset "/rst_ps8_0_100M"} pl_clk1 {id "3" is_default "false" proc_sys_reset "/proc_sys_reset_0"}} [get_bd_cells /zynq_ultra_ps_e_0]
set_property PFM.AXI_PORT {M_AXI_HPM0_FPD {memport "M_AXI_GP" sptag "" memory ""} M_AXI_HPM0_LPD {memport "M_AXI_GP" sptag "" memory ""} S_AXI_HP0_FPD {memport "S_AXI_HP" sptag "" memory ""}} [get_bd_cells /zynq_ultra_ps_e_0]
set_property PFM.AXI_PORT {M_AXI_HPM0_FPD {memport "M_AXI_GP" sptag "" memory ""} M_AXI_HPM0_LPD {memport "M_AXI_GP" sptag "" memory ""} S_AXI_HP0_FPD {memport "S_AXI_HP" sptag "" memory ""}} [get_bd_cells /zynq_ultra_ps_e_0]
set_property PFM.AXI_PORT {M_AXI_HPM0_FPD {memport "M_AXI_GP" sptag "" memory ""} M_AXI_HPM0_LPD {memport "M_AXI_GP" sptag "" memory ""} S_AXI_HP0_FPD {memport "S_AXI_HP" sptag "" memory ""}} [get_bd_cells /zynq_ultra_ps_e_0]
Wrote  : < <project_directory>/FM191_ZU4CG.srcs/sources_1/bd/design_1/design_1.bd> 
Wrote  : < <project_directory>/FM191_ZU4CG.srcs/sources_1/bd/design_1/ui/bd_1f5defd0.ui> 
generate_target all [get_files  /home/fatima/work/ZU4CG_HDMI/VCS-1_FM191-ZU4CG_HDMI_FW.xpr/FM191_ZU4CG/FM191_ZU4CG.srcs/sources_1/bd/design_1/design_1.bd]
export_ip_user_files -of_objects [get_files /home/fatima/work/ZU4CG_HDMI/VCS-1_FM191-ZU4CG_HDMI_FW.xpr/FM191_ZU4CG/FM191_ZU4CG.srcs/sources_1/bd/design_1/design_1.bd] -no_script -sync -force -quiet
create_ip_run [get_files -of_objects [get_fileset sources_1] /home/fatima/work/ZU4CG_HDMI/VCS-1_FM191-ZU4CG_HDMI_FW.xpr/FM191_ZU4CG/FM191_ZU4CG.srcs/sources_1/bd/design_1/design_1.bd]
export_simulation -of_objects [get_files <project_directory>/FM191_ZU4CG.srcs/sources_1/bd/design_1/design_1.bd] -directory <project_directory>/FM191_ZU4CG/FM191_ZU4CG.ip_user_files/sim_scripts -ip_user_files_dir <project_directory>/FM191_ZU4CG/FM191_ZU4CG.ip_user_files -ipstatic_source_dir <project_directory>/FM191_ZU4CG/FM191_ZU4CG.ip_user_files/ipstatic -lib_map_path [list {modelsim=<project_directory>/FM191_ZU4CG/FM191_ZU4CG.cache/compile_simlib/modelsim} {questa=<project_directory>/FM191_ZU4CG/FM191_ZU4CG.cache/compile_simlib/questa} {ies=/home/fatima/work/ZU4CG_HDMI/VCS-1_FM191-ZU4CG_HDMI_FW.xpr/FM191_ZU4CG/FM191_ZU4CG.cache/compile_simlib/ies} {xcelium=/tools/Xilinx/Vivado/2018.3/VCS-1_FM191-ZU4CG_FW_hdmi/FM191_ZU4CG/FM191_ZU4CG.cache/compile_simlib/xcelium} {vcs=/home/fatima/work/ZU4CG_HDMI/VCS-1_FM191-ZU4CG_HDMI_FW.xpr/FM191_ZU4CG/FM191_ZU4CG.cache/compile_simlib/vcs} {riviera=<project_directory>/FM191_ZU4CG/FM191_ZU4CG.cache/compile_simlib/riviera}] -use_ip_compiled_libs -force -quiet
write_dsa -include_bit  /<platform_creation_for_SDSoC>/hw/zu4cg_fm191.dsa`