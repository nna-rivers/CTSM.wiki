
## This summarizes how to checkout the model and setup a case.  
### Updated March 30, 2020.

This summarizes how to checkout the RASM/CTSM model and setup a case.   This works on cheyenne.

### To check out:

```
setenv NPSREPO https://svn.nps.edu/repos/racm
svn co $NPSREPO/rasm/branches/nna rasm_nna
cd rasm_nna/models/lnd
git clone https://github.com/apcraig/ctsm
cd ctsm
git checkout tc/rasm_port
./manage_externals/checkout_externals -e Externals_CLM.cfg 
edit src/fates/main/FatesInterfaceMod.F90
   at line 862, change use CLMFatesParamInterfaceMod to use CLMFates_ParamInterfaceMod
./genf90_script.csh
```

### To setup a test case:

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

### To run the test suite:

```
cd rasm_nna/scripts
./create_test_suite -input_list cheyenne.nna.auxtest -testid nnat20 -generate rasm_nnat20 -compare rasm_nnat10
```

