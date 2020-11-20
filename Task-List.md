
## General Task List

Updated Nov 20, 2020

- [X] Create NNA branch in RASM
- [X] Establish CTSM github repo for project (https://github.com/nna-rivers/CTSM)
  - [X] Establish process for updates to NNA CTSM repo and updates from CESM CTSM repo
- [X] Setup input data space on cheyenne for NNA (/glade/p/ral/hap/common_data/rasm)
- [X] Port RASM to cheyenne, get RASM test suite working focused on RI and RF configurations
- [X] Port CTSM into RASM and run with CESM f19_g17 I (NI_CLMG) compset
  - [ ] Validate
  - [ ] Sort out namelist file setup (move to build-namelist)
  - [ ] Update to recent CTSM release
  - [ ] Pull in hillslope mods
- [X] Generate CTSM Arctic 50km input datasets
- [X] Run RASM with CTSM 50km Arctic Grid
  - [X] w5a_w5a NI
  - [X] w5a_a94 NIR
  - [X] w5a_a94 NFR
- [ ] Validate w5a_a94 NFR
- [X] CTSM exact restart testing
- [X] Generate CTSM Alaska 12km input datasets
- [X] Run RASM with CTSM 12km Alaska Grid
  - [X] datm+CTSM (NI)
  - [X] WRF+CTSM (NF)
  - [ ] performance tuning
  - [ ] validate science
- [ ] Generate CTSM Alaska 4km input datasets
- [ ] Run RASM with CTSM 4km Alaska Grid
  - [ ] datm+CTSM
  - [ ] WRF+CTSM
  - [ ] performance tuning
  - [ ] validate science

