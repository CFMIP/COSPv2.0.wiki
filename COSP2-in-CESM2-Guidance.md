At this time, COSP2 has been implemented with CESM1/CAM6 physics and released to the public.  Here we provide answers to some frequently asked questions.  COSP2/CESM2 contacts are Jennifer Kay (University of Colorado/CIRES), Dustin Swales (University of Colorado/CIRES) and Brian Medeiros (NCAR).

**What is the easiest way to run COSP within CAM and look at COSP diagnostics using the AMWG diagnostics package?**  The instructions below assume you are running on Cheyenne but steps will be similar on other supercomputers.
1. Get the CESM2 code from github and check out the externals (including CAM with COSP2)  
`git clone https://github.com/ESCOMP/cesm.git cesm2`  
`cd cesm2`  
`./manage_externals/checkout_externals`
2. Create the case and go to your case directory  
`cd cime/scripts`  
`./create_newcase --case /glade/u/home/$USER/$CASE_NAME --compset B1850 --res f09_g17`  
`cd /glade/u/home/$USER/$CASE_NAME`
3) Configure CAM so that you compile with COSP  
`./xmlchange CAM_CONFIG_OPTS="-phys cam6 -co2_cycle -cosp`
4) Set up the case  
`./cesm_setup`
5) Edit the CAM namelist by adding text to user_nl_cam to run/configure COSP.  The simplest option is to run with cosp_amwg set to true. With this setting in the CAM namelist, you will run the radar, lidar, modis, misr and isccp simulators, and save the monthly COSP outputs needed for the AMWG diagnostics package in the CAM h0 history files.  
`cosp_amwg=.true.`  
Note that setting cosp_amwg=.true. is the equivalent of setting the following CAM namelist options:  
`cosp_histfile_num = 1`  
`cosp_lisccp_sim = .true.`  
`cosp_lradar_sim = .true.`  
`cosp_llidar_sim = .true.`  
`cosp_lmisr_sim = .true.`  
`cosp_lmodis_sim = .true.`  
`cosp_nradsteps = 3`  
`cosp_ncolumns = 10`  
A complete list of COSP-related CAM namelist options is provided below.  
6) Build the model and Run CESM for at least one year including months needed for DJF averaging.  
`qcmd -- ./case.build`  
`./xmlchange STOP_OPTION="nmonths",STOP_N=1`    
`./xmlchange REST_N=1,REST_OPTION="nmonths",RESUBMIT=0,CONTINUE_RUN=FALSE`  
`./xmlchange PROJECT=$PROJECTCODE,JOB_WALLCLOCK_TIME="01:00:00",JOB_QUEUE="regular"`  
`./case.submit`  
7) Run the latest version of the [AMWG Diagnostics Package](http://www.cesm.ucar.edu/working_groups/Atmosphere/amwg-diagnostics-package/) on your outputs.  

**What COSP2 outputs available in CESM2/CAM6?**  
CALIPSO (+OPAQ outputs new in COSP2)  
CloudSat (+PREC outputs new in COSP2)  
MISR  
MODIS (2 new outputs in COSP2)  
ISCCP  

**What COSP namelist options are available in CAM?**  
CAM namelist variables for COSP available with CESM1_1_1 and after, default values are in ():  
cosp_amwg (.true.)  
cosp_lite (.false.)  
cosp_runall (.false.)  
cosp_passive (.false.)  
cosp_histfile_num (1) (NOTE: The cam html namelist documentation is wrong. It is says 2, but the default is actually 1.)  
cosp_histfile_aux (.false.)  
cosp_histfile_aux_num (2)  
cosp_nradsteps (1)  
cosp_ncolumns (50)  
cosp_lmisr_sim (.false.)  
cosp_lisccp_sim (.false.)  
cosp_lradar_sim (.false.)  
cosp_llidar_sim (.false.)  
cosp_lmodis_sim (.false.)  
cosp_lfrac_out (.false.)  

Jen's description/notes on namelist options:  
###################################  
cosp_amwg (.true.)  
###################################  
If true, COSP cloud simulators are run to produce all output required for the COSP plots in the AMWG diagnostics package. sets cosp_ncolumns=10 and cosp_nradsteps=3 (appropriate for COSP statistics derived from seasonal averages), and runs MISR, ISCCP, MODIS, CloudSat radar and CALIPSO lidar simulators (cosp_lmisr_sim=.true.,cosp_lisccp_sim=.true., cosp_lmodis_sim=.true.,cosp_lradar_sim=.true.,cosp_llidar_sim=.true.). This default logical is set in cospsimulator_intr.F90. (n/a in cam5.1, available after cam5_1_16 and in cam5.1.1/cesm1.0.4).  
###################################  
cosp_lite (.false.)  
###################################  
If true, the COSP cloud simulators are run to produce select output for the AMWG diagnostics package. sets cosp_ncolumns=10 and cosp_nradsteps=3 (appropriate for COSP statistics derived from seasonal averages), and runs MISR, ISCCP, MODIS, and CALIPSO lidar simulators (cosp_lmisr_sim=.true.,cosp_lisccp_sim=.true., cosp_lmodis_sim=.true.,cosp_llidar_sim=.true.). This default logical is set in cospsimulator_intr.F90. (n/a in cam5.1, available after cam5_1_16 and in cam5.1.1/cesm1.0.4).  
###################################  
cosp_runall (.false.)  
###################################  
If true, run all simulators using the default values cosp_ncolumns=50 and cosp_nradsteps=1. This option is mainly intended for testing, but it also must be used in order to output the input fields needed to run the simulator in an offline mode (via setting cosp_histfile_aux=.true.). (n/a in cam5.1, available after cam5_1_16 and in cam5.1.1/cesm1.0.4).  
###################################  
cosp_passive (.false.)  
###################################  
If true, the passive COSP cloud simulators are run to produce select output for the AMWG diagnostics package. sets cosp_ncolumns=10 and cosp_nradsteps=3 (appropriate for COSP statistics derived from seasonal averages), and runs MISR, ISCCP, and MODIS simulators (cosp_lmisr_sim=.true.,cosp_lisccp_sim=.true.,cosp_lmodis_sim=.true.). This default logical is set in cospsimulator_intr.F90. (n/a in cam5.1, available after cam5_1_16 and in cam5.1.1/cesm1.0.4).  
###################################  
cosp_active (.false.)  
###################################  
If true, the active COSP cloud simulators are run to produce select output for the AMWG diagnostics package. sets cosp_ncolumns=10 and cosp_nradsteps=3 (appropriate for COSP statistics derived from seasonal averages), and runs CloudSat radar and CALIPSO lidar simulators (cosp_lradar_sim=.true.,cosp_llidar_sim=.true.). This default logical is set in cospsimulator_intr.F90. (n/a in cam5.1, available after cam5_1_16 and in cam5.1.1/cesm1.0.4).  
###################################  
cosp_isccp (.false.)  
###################################  
If true, the ISCCP cloud simulator is run to produce select output for the AMWG diagnostics package. sets cosp_ncolumns=10 and cosp_nradsteps=3 (appropriate for COSP statistics derived from seasonal averages), and runs ISCCP simulator (cosp_lmisr_sim=.false.,cosp_lisccp_sim=.true., cosp_lmodis_sim=.false.,cosp_lradar_sim=.false.,cosp_llidar_sim=.false.). This default logical is set in cospsimulator_intr.F90. (n/a in cam5.1, available after cam5_1_16 and in cam5.1.1/cesm1.0.4).  
###################################  
cosp_histfile_num (1)  
###################################  
The namelist variable sets the cam history tape number for COSP output.
e.g., the default is "1", which means that COSP output will be written to *h0* CAM history files.
If you are writing monthly outputs, COSP output must be written to the *h0* CAM history files. Monthly averaged outputs from CAM are only supported on the *h0* CAM history files.  
###################################  
cosp_histfile_aux (.false.)  
###################################  
The namelist variable allows you to save all of the inputs needed to run the COSP simulator. It is intended for debug purposes. NOTE: This namelist option only works when cosp_runall=.true., i.e., when no specific simulators are set within the namelist e.g., the default is "false".  
###################################  
cosp_histfile_aux_num (2)  
###################################  
The namelist variable allows you to specify the history file where you will save all of the inputs needed to run the COSP simulator. e.g., the default is "2", which saves the outputs on the *h1*.nc history files  
###################################  
cosp_nradsteps (1)  
###################################  
The namelist variable sets the frequency at which is COSP is called.
e.g., the default is "1", which means that COSP is called at every radiation timestep. If set to a number larger than 1, COSP is called at every cops_nradsteps radiation timestep. e.g., if set to 2, COSP would be called every other radiation timestep.
NOTE: If saving instantaneous outputs and calling COSP at a frequency that is less often than every radiation timestep, the CAM history files will be the same size and have no data for the timesteps in which COSP was not called.  
###################################  
cosp_ncolumns (50)  
###################################  
I included the number of subcolumns run within COSP as a namelist variable because I thought this might be something that the user would want to change. All other cosp input values are hard-coded to the defaults for CFMIP in cospsimulator_intr.F90.
50 is the recommended value for long averages (e.g., months).
For forecasts, Yuying/Jim had to use a larger number to get convergence between off-line and in-line results - e.g., 250.  
###################################  
cosp_lmisr_sim (.false.)  
cosp_lisccp_sim (.false.)  
cosp_lradar_sim (.false.)  
cosp_llidar_sim (.false.)  
cosp_lmodis_sim (.false.)  
###################################  
When called by any other method but the cosp_runall flag, the misr/isccp/modis simulators are run on day columns only. For example, setting the following in the namelist would run just the ISCCP simulator on the day columns and save all of the ISCCP output fields:
cosp_lisccp_sim = .true.
When the MODIS simulator is run, the ISCCP simulator is automatically also run.
cosp_lmodis_sim = .true.
By default, the radar/lidar simulators are run on all columns.  
###################################  
cosp_lfrac_out (.false.)  
###################################  
The option to include sub-column output (cosp_lfrac_out) on the COSP history files is included as a namelist variable. Sub-column calculations aren't turned off and on. When both the isccp/misr/modis simulators and the radar/lidar simulators are run, sub-column output is saved from the isccp/misr/modis simulator columns. Sub-column outputs cannot be averaged, and thus can only be saved as instantaneous outputs. Setting avgflag_pertape = 'A' with cosp_lfrac_out = .true. will cause the model to crash "CHECK_ACCUM" error.  
