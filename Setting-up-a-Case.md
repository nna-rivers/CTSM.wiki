
## This summarizes how to checkout the model and setup a case.  
### Updated Mar 13, 2023.

This summarizes how to checkout the RASM/CTSM model and setup a case.   This works on cheyenne.

***

### Production Setup

```
set casename = NNA.4km.hERA5.1990.001
set casename = NNA.4km.fPGWa.2030.001
```

where h/f=historical/future, 1990 is the case start year, ERA5 is the forcing, 001 is the run id.

There are now multiple compsets, NFE5 is the historical, NFE5m is the PGW median, NFE5h is the PGW high

```
./create_newcase -case $casename -res n04a_n04a -compset NFE5 -mach cheyenne_intel
cd $casename
./xmlchange DOUT_S=TRUE
./xmlchange STOP_OPTION=nmonth
./xmlchange STOP_N=1
./xmlchange RUN_STARTDATE=1989-06-01
./xmlchange RESUBMIT=12
./xmlchange SSTICE_YEAR_ALIGN=1989
./xmlchange SSTICE_YEAR_START=1989
./xmlchange SSTICE_YEAR_END=2021
./cesm_setup
# edit Buildconf/ctsm.buildnml.csh, comment out 
#   cp $CODEROOT/lnd/ctsm/bld_rasm/namelist_files/lnd_in.$RESOLUTION $CASEBUILD/ctsmconf/lnd_in
# edit Buildconf/ctsmconf/lnd_in and update the IC if needed
./*.build
# edit $casename.run, 
#   change queue run length
#   uncomment nna_postproc_all.csh line
# check whether prescribed_ice_fill = .true. needs to be added to user_nl_cice
./*.submit
```

This will automatically resubmit the job 13 times, RESUBMIT is decremented with each resubmission and then stopped when RESUBMIT=0.  You can update the RESUBMIT value anytime (setting it to 0 to stop resubmission or increasing the value to extend the run).

***

Notes for PGW
- configure.wrf compile with GHG, in wrf.buildexe.csh
- copy in CAMtr_volume_mixing_ratio file to run directory, in wrf.buildnml.csh
- WRF bc dataset, boundvers in wrf.buildnml.csh
- CTSM initial condition file, in lnd_in
- user_docn SST dataset
- cice SST/CI dataset, SSTICE vars in env_run
- RUN_STARTDATE

***

Notes for ASD

- check calendar is NO_LEAP
- set use_leap_years=.false. in ice_in
- check WRF bc filenames
- check CTSM IC
- check SST/CI dataset
- check RUN_STARTDATE
- turn on CICE fill, prescribed_ice_fill = .true. in ice_in
- set stream_fillread in cice, stream_fillread = '/glade/u/home/tcraig/inputdata/ice/cice/map_0.25x0.25_n12a_nn_230427.nc'
- set WRF CPP GHG and copy in CAMtr_volume_mixing_ratio file to run directory, in wrf.buildnml.csh

***

### To check out the latest version:

```
setenv NPSREPO https://svn.nps.edu/repos/racm
svn co $NPSREPO/rasm/branches/nna rasm_nna
cd rasm_nna/models/lnd
git clone https://github.com/nna-rivers/ctsm
cd ctsm
./manage_externals/checkout_externals -e Externals_CLM.cfg 
./genf90_script.csh
```

### To check out with old CTSM:

```
setenv NPSREPO https://svn.nps.edu/repos/racm
#svn co $NPSREPO/rasm/branches/nna rasm_nna
svn co $NPSREPO/rasm/branch_tags/nna_tags/nna_06_trunkr2051 rasm_nna.old
cd rasm_nna.old/models/lnd
git clone https://github.com/nna-rivers/ctsm
cd ctsm
git checkout 30be255
./manage_externals/checkout_externals -e Externals_CLM.cfg 
edit src/fates/main/FatesInterfaceMod.F90
   at line 862, change use CLMFatesParamInterfaceMod to use CLMFates_ParamInterfaceMod
./genf90_script.csh
```

***

### To setup a case:

```
cd rasm_nna/scripts
set casename = NIC11
./create_newcase -case $casename -res f19_g17 -compset NI_CLMG -mach cheyenne_intel
cd $casename
./cesm_setup
./xmlchange DOUT_S=FALSE,INFO_DBUG=2
./*.build
./*.submit
```

***

### To run the test suite:

```
cd rasm_nna/scripts
./create_test_suite -input_list cheyenne.nna.auxtest -testid nnat20 -generate rasm_nnat20 -compare rasm_nnat10
```

***

### Setting up 50km RFR (WRF+VIC) and NFR (WRF+CTSM) test/debug configurations:

RFR:

```
cd rasm_nna/scripts
set casename = RFR50a
./create_newcase -case $casename -res w5a_a94 -compset RFR -mach cheyenne_intel
cd $casename
./cesm_setup
./xmlchange DOUT_S=FALSE,INFO_DBUG=2,HIST_OPTION=nsteps,HIST_N=1
./*.build
./*.submit
```

NFR:

Same as RFR except use a different casename and the compset is NFR instead of RFR

```
set casename = NFR50a
./create_newcase -case $casename -res w5a_a94 -compset NFR -mach cheyenne_intel
cd $casename
./cesm_setup
./xmlchange DOUT_S=FALSE,INFO_DBUG=2,HIST_OPTION=nsteps,HIST_N=1
./*.build
./*.submit
```

### Setting up NNA 12km NI (datm+CTSM) and NF (WRF+CTSM) test/debug configurations:

NI (NI_CLMG):

```
cd rasm_nna/scripts
set casename = NI12a
./create_newcase -case $casename -res n12a_n12a -compset NI_CLMG -mach cheyenne_intel
cd $casename
./cesm_setup
./xmlchange DOUT_S=FALSE,INFO_DBUG=2,HIST_OPTION=nsteps,HIST_N=1
./*.build
./*.submit
```

NF:

```
set casename = NF12a
./create_newcase -case $casename -res n12a_n12a -compset NF -mach cheyenne_intel
cd $casename
./cesm_setup
./xmlchange DOUT_S=FALSE,INFO_DBUG=2,HIST_OPTION=nsteps,HIST_N=1
./*.build
./*.submit
```

NFE5:

```
set casename = NFE512a
./create_newcase -case $casename -res n12a_n12a -compset NFE5 -mach cheyenne_intel
cd $casename
./cesm_setup
./xmlchange DOUT_S=FALSE,INFO_DBUG=2,HIST_OPTION=nsteps,HIST_N=1
./*.build
./*.submit
```

### Setting up NNA 4km NFE5 (WRF+CTSM with ERA data ocean/ice) test/debug configurations:

```
set casename = NFE504a
./create_newcase -case $casename -res n04a_n04a -compset NFE5 -mach cheyenne_intel
cd $casename
./cesm_setup
./xmlchange DOUT_S=FALSE
./*.build
./*.submit
```


Some tips:

- casename can be any name you want.  It can be useful to setup a sequence of cases NFR50a, NFR50b, NFR50c, etc as progress is made to preserve earlier results for comparison.  You will have to setup and build each case from scratch.  In general, running a case multiple times (which is typical during debugging and testing) will overwrite prior results.  You do not have to use the variable casename above, that name can also be hardwired into the ./create_newcase command line.
- The xmlchange noted above turns off short term archiving, increases some output in the log files, and turns on coupler history files each timestep.  These can also be changed by editing env_run.xml directly.  In production, recommend using 

   ```
   ./xmlchange DOUT_S=TRUE,INFO_DBUG=1,HIST_OPTION=nmonths,HIST_N=1
   ```

- The run directory on cheyenne will be /glade/scratch/$username/$casename/run.  You can find log and history files there.
- The coupler history file variable names have a particular naming convention.  "l2x" are fields sent to the coupler from the land model.  "x2l" are fields sent to the land model from the coupler.
- WRF can take several minutes to build and it will always build from scratch when running *.build.  If changes are made to another component, you can turn off the WRF build by editing the *.build file.  Search for
   ```
     #--- Set component specific variables                                                         
     if ( $model != cpl ) then
   #  if ( $model != cpl && $model != atm) then                                                    
   ```

   and swap the if lines to

   ```
     #--- Set component specific variables                                                         
  #   if ( $model != cpl ) then
     if ( $model != cpl && $model != atm) then                                                      
  ```
  This is recommended if CTSM or any other model is being modified for debugging and testing when WRF remains unchanged.  The build process will speed up significantly.  Just remember that if you do want to recompile WRF at any point, you will need to change the lines back to their original state.  And, of course, you need to build WRF the first time you build any case.

- The CTSM namelist file for this case is rasm_nna/models/lnd/ctsm/bld/namelist_files/lnd_in.wr50a.  This file is copied to /Buildconf/ctsmconf/lnd_in in the case directory and then to the run directory by Buildconf/ctsm.buildnml.csh.  ctsm.buildnml.csh is executed every time the model is built or run.  To modify the ctsm namelist, do the following
   - edit Buildconf/ctsm.buildnml.csh and comment out the following line
      ```
      cp $CODEROOT/lnd/ctsm/bld/namelist_files/lnd_in.$RESOLUTION $CASEBUILD/ctsmconf/lnd_in
      ```
      at about line 32.  This will turn off the overwriting of the Buildconf/ctsmconf/lnd_in file from the version under models/lnd/ctsm/bld/namelist_files.
   - edit Buildconf/ctsmconf/lnd_in, this file will automatically be copied into the run directory every time the model is run by line 49 of ctsm.buildnml.csh.
   - remember that ctsm.buildnml.csh is executed when the model runs.   So if you change lnd_in (or other case settings) between the time you submit and the model runs, those changes will be used.
- The WRF namelist file is defined in rasm_nna/models/atm/wrf/bld/wrf.buildnml.csh.  The namelist is catted from that file.  Be careful, there are two namelists, one for RASM 50/25km and the other for NNA 12km.  If you are going to modify that namelist settings, make sure you do it to the correct group.  The wrf.buildnml.csh file is copied into your $CASE/Buildconf directory.  You should edit that version if you are working in a case.  If you want those changes to take effect in future cases, you need to copy that file back to the models/atm/wrf/bld directory.
- The default calendar is noleap except for the NF* n12a configurations where the default is gregorian.  To change back to noleap, set CALENDAR in env_build.xml to NO_LEAP and set use_leap_years=.false. in user_nl_cice. 

       