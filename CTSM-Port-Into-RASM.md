
## Recent Updates (Sept 30, 2020)

CTSM

- Modify
  - add check for tiny negative precip values sent as coupling fields and set them to zero.  These values seems to be creating problems for the CTSM soil model.  Done in ctsm/src/cpl/mct/lnd_import_export.F90
  - Add 50km input files and script support.  lnd_in is currently hardwired and the buildexe and buildnml are simple scripts NOT leveraging the configure and build-namelist infrastructure.
  - Update logz0 coupling
    - Calculate gridcell level momentum roughness length needed for WRF.  Merge z0m_actual_patch update from ctsm master, (added to ctsm 7/6/20 from Bill Sacks lilac_cap branch from 1/25/20.  Done via "git cherry-pick d1f8a1d31c7ede748"
    - Rename coupling field from z0m_grc to logz0m_grc
    - Convert p2g aggregation from z0m to log(z0m) to improve science consistent with VIC

## Initial Migration of CTSM to RASM

```
CTSM
  Using #5cc4ede4ffebf from NNA CTSM

  Modify
  - src/cpl/mct/clm_cpl_indices.F90
    comment out coupling fields that don't exist in RASM
  - src/cpl/mct/lnd_comp_mct.F90
    update init/run/final interfaces to RASM standard, add back _ss arguments
  - src/cpl/mct/lnd_import_export.F90
    comment out coupling fields that don't exist and make consistent with RASM
  - src/utils/clmfates_paraminterfaceMod.F90
    rename module from CLMFatesParamInterfaceMod to CLMFates_ParamInterfaceMod to be 
    consistent with filename for Dependency build
  - src/main/pftconMod.F90
    change CLMFatesParamInterfaceMod to new module name
  - src/fates/main/FatesInterfaceMod.F90
    change CLMFatesParamInterfaceMod to new module name
  - src/main/ncdio_pio.F90.in
    modifications needed for shr_pio_getioformat

  Add
  - src/utils/shr_assert.h 
    from cesm2.1.3 cime/src/share/include
  - src/utils/dynamic_vector_procdef.inc
    from cesm2.1.3 cime/src/share/include
  - src/utils/dynamic_vector_typedef.inc
    from cesm2.1.3 cime/src/share/include
  - bld/*
    use rasm clm scripts and modify for ctsm
    manually copy in namelist file for now

  Generate and add files using genf90.pl (taken from cesm2.1.3)
  - src/dyn_subgrid/dynVarMod.F90
  - src/dyn_subgrid/dynVarTimeInterpMod.F90
  - src/dyn_subgrid/dynVarTimeUninterpMod.F90
  - src/init_interp/initInterp2dvar.F90
  - src/main/ncdio_pio.F90
    after a couple modifications needed for shr_pio_getioformat (see above)
  - src/utils/restUtilMod.F90
  - src/utils/array_utils.F90


DATM

  Modify
  Add CLMGSWPv3 forcing for f19_g17 I compset testing
  - bld/namelist_files/namelist_defaults_datm.xml
  - bld/namelist_files/namelist_definition_datm.xml


DRV

  Add/Modify
  - shr/glc_elevclass_mod.F90
    from cesm2.1.3 cime/src/drivers/mct/shr
  - shr/shr_expr_parser_mod.F90
    from cesm2.1.3 cime/src/drivers/mct/shr
  - shr/shr_fire_emis_mod.F90
    from cesm2.1.3 cime/src/drivers/mct/shr
  - shr/seq_drydep_mod.F90
    copy from cesm2.1.3 cime/src/drivers/mct/shr
  - shr/seq_flds_mod.F90
    add Sa_topo coupling field
    update shr_megan_readnl and shr_drydep_readnl interface to add ID
    add call to glc_elevclass_init(10) to support CTSM
  - shr/shr_megan_mod.F90
    copy from cesm2.1.3 cime/src/drivers/mct/shr


CSM_SHARE

  Add/Modify
  - shr/shr_assert.h
    from cesm2.1.3 cime/src/share/include
  - shr/shr_assert_mod.F90
    from cesm2.1.3 cime/src/share/util/shr_assert_mod.F90.in after passing thru cesm2.1.3 genf90.pl
  - shr/shr_frz_mod.F90
    from cesm2.1.3 cime/src/share/util/shr_frz_mod.F90.in after passing thru cesm2.1.3 genf90.pl
  - shr/shr_infnan_mod.F90
    from cesm2.1.3 cime/src/share/util/shr_infnan_mod.F90.in after passing thru cesm2.1.3 genf90.pl
  - shr/shr_kind_mod.F90
    copy from cesm2.1.3 cime/src/share/util
  - shr/shr_log_mod.F90
    copy from cesm2.1.3 cime/src/share/util
  - shr/shr_nl_mod.F90
    copy from cesm2.1.3 cime/src/share/util
  - shr/shr_spfn_mod.F90
    copy from cesm2.1.3 cime/src/share/util
  - shr/shr_strconvert_mod.F90
    copy from cesm2.1.3 cime/src/share/util
  - shr/shr_string_mod.F90
    copy from cesm2.1.3 cime/src/share/util
    add back in shr_string_leftalign


SCRIPTS
  - ccsm_utils/Case.template/config_compsets.xml
    add compsets NI, NI_CLMG
  - ccsm_utils/Case.template/config_definition.xml
    add ctsm, CTSM variables, and CLMGSWP3v1 datm forcing
  - ccsm_utils/Case.template/config_grid.xml
    add f19_g17
  - ccsm_utils/Machines/config_machines.xml
    update DIN_LOC_ROOT_CLMFORC directory
  - ccsm_utils/Testlists/cheyenne.nna.auxtest
    add f19_g17 NI_CLMG test
```
