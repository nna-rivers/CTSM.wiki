
### Create scrip grid file from WRF grid file

- cd /glade/work/tcraig/NNA/newgrid
- edit WRF2Scrip.F90 "input settings" section
```
          grid_name     = 'nna12a, NNA 12km Grid', &`
          `user_date     = 'T. Craig, Nov 2, 2020', &`
          `history       = 'Initial NNA Alaska 12km grid', &`
          `grid_file_in  = '/glade/work/anewman/oconus/alaska/wrf/static/rasm/ctsm_land_12km.nc',` &  ! WRF grid`
          `grid_file_out = 'nna12a_201105.nc'   ! Scrip output grid
```
- ./go.WRF2Scrip.csh to compile
- ./WRF2Scrip to run
- copy scrip grid file to /glade/p/cesmdata/cseg/mapping/grids/
```
  cp nna12a_201105.nc /glade/p/cesmdata/cseg/mapping/grids/
```

### Create conservative mapping file with appropriate ocean mask from scrip grid file

- cd /glade/work/tcraig/mapping_cime/gen_mapping_files
- see README.tc for some brief notes
- create a "go.csh.nna12a_nna12a" type file
- login to cheyenne node and run script
```
  qsub -I -l select=1:ncpus=36:mpiprocs=36 -l walltime=1:00:00 -q regular -A UCUB0089
  ./go.csh.nna12a_nna12a
  exit
```
- verify output
- copy mapping files to /glade/p/ral/hap/common_data/rasm/inputdata/cpl/cpl6/
```
  cp map*nna12a*.nc /glade/p/ral/hap/common_data/rasm/inputdata/cpl/cpl6/
```


### Create domain files

- cd /glade/work/tcraig/mapping_cime/gen_domain_files
- see README.tc for brief notes
- run gen_domain interactively and copy files to /glade/p/ral/hap/common_data/rasm/inputdata/share/domains
```
  ./gen_domain -m $NNADATA/inputdata/cpl/cpl6/map_nna12_TO_nna12_aave.201103.nc -o nna12 -l nna12
  cp domain.*.nna12a /glade/p/ral/hap/common_data/rasm/inputdata/share/domains/
```

### Create ctsm input files
- See https://github.com/nna-rivers/CTSM/issues/1
- create ctsm map data
```
  cd /glade/work/tcraig/NNA/ctsm_master/tools/mkmapdata
  emacs -nw go.mkmapdata.csh
  qsub go.mkmapdata.csh  
```
- create ctsm surface datasets and copy surface datasets to /glade/p/ral/hap/common_data/rasm/inputdata/lnd/clm2/surfdata/
```
  cd ../mksurfdata_map
  ./mksurfdata.pl -res usrspec -usr_gname nna12a -usr_gdate 201106
  cp surfdata_nna12a_hist_78pfts_CMIP6_simyr*.nc /glade/p/ral/hap/common_data/rasm/inputdata/lnd/clm2/surfdata/
```
### Create WRF input datasets
  - wrfinput, wrfbdy, wrffdda files from WRF

### Update rasm_nna branch

- cd /glade/work/tcraig/NNA/rasm_nna
- Add nna12a to rasm, modify
  - scripts/ccsm_utils/Case.template/config_compsets.xml
  - scripts/ccsm_utils/Case.template/config_definition.xml
  - scripts/ccsm_utils/Case.template/config_grid.xml
  - scripts/ccsm_utils/Machines/config_pes.xml
  - models/drv/bld/namelist_files/namelist_defaults_drv.xml
- Add nna12a to ctsm, modify
  - models/lnd/ctsm/bld/config_files/config_definition.xml
  - models/lnd/ctsm/bld/namelist_files/namelist_defaults_clm.xml
  - models/lnd/ctsm/bld/namelist_files/namelist_definition.xml
- Add nna12a to wrf, modify
  - models/atm/wrf/bld/wrf.buildexe.csh
  - models/atm/wrf/bld/wrf.buildnml.csh

- Create new ctsm lnd_in and ctsm.input_data_list files for the new resolution from existing files,
```
  cp models/lnd/ctsm/bld/namelist_files/lnd_in.wr50a models/lnd/ctsm/bld/namelist_files/lnd_in.nna12a
  cp models/lnd/ctsm/bld/namelist_files/ctsm.input_data_list.wr50a models/lnd/ctsm/bld/namelist_files/ctsm.input_data_list.nna12a
```
- Edit the lnd_in and ctsm.input_data_list files and change at least the fatmlndfrc (domain.lnd) and the fsurdat (surfdata) filename.

- Update the wrf namelist in models/atm/wrf/bld/wrf.buildnml.csh



