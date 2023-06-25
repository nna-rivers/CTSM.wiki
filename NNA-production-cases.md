
color key

* $\textcolor{blue}{\textsf{blue = production}}$
* $\textcolor{pink}{\textsf{pink = particularly buggy run}}$


## 4km

* **$\textcolor{pink}{\textsf{NNA.4km.hERA5.2012.001}}$** - 4/22/22.  14 month historical test run from May, 1, 2012.  CTSM was incorrectly started from July 1, 2012.
* **NNA.4km.hERA5.2012.002** - 4/26/22.  Test run with CTSM initial condition on May 1, 2012 to compare to NNA.4km.hERA5.2012.001.
* **$\textcolor{blue}{\textsf{NNA.4km.hERA5.1989.003}}$** - 5/24/22.  June 1, 1989 initial condition, 30 year production run.  Note that sea ice fill is not turned on (affects near coast ice fractions).  Note that WRF topo smoothing on the boundary is OFF.
* **$\textcolor{blue}{\textsf{NNA.4km.fPGWh.2033.004}}$** - 3/27/23.  June 1, 2033 high initial condition, -DCLWRFGHG, PGW high WRF/SST/CI forcing, 30 year production run.  Note that sea ice fill is not turned on (affects near coast ice fractions).  Note that WRF topo smoothing on the boundary is OFF.  
  * Had to rerun Sep 1, 2045 to Dec 1, 2045 due to corrupt data, verified bit-for-bit, overwrote old data for this period.  
  * Ended up with identical data on CTSM h2 files 2045-08-30 and 2045-08-31 and an error in a timestamp.
* **$\textcolor{blue}{\textsf{NNA.4km.fPGWm.2033.005}}$** - 3/27/23.  June 1, 2033 median initial condition, -DCLWRFGHG, PGW median WRF/SST/CI forcing, 30 year production run.  Note that sea ice fill is not turned on (affects near coast ice fractions).  Note that WRF topo smoothing on the boundary is OFF.
* **NNA.4km.hC2LE2.1989.006** - 6/20/23.  June 1, 1989 CESM2LE 1031-002 initial conditions and atm/sst/ci forcing, -DCLWRFGHG with SSP370 CAMtr_vmr file, 30 year production run.  Note that sea ice fill is turned on (affects near coast ice fractions).  Note that WRF topo smoothing on the boundary is OFF.
* **NNA.4km.fC2LE2.2033.007** - 6/20/23.  June 1, 2033 CESM2LE 1031-002 initial conditions and atm/sst/ci forcing, -DCLWRFGHG with SSP370 CAMtr_vmr file, 30 year production run.  Note that sea ice fill is turned on (affects near coast ice fractions).  Note that WRF topo smoothing on the boundary is OFF.
* **NNA.4km.hC2LE4.1989.008** - 6/22/23.  June 1, 1989 CESM2LE 1071-004 initial conditions and atm/sst/ci forcing, -DCLWRFGHG with SSP370 CAMtr_vmr file, 30 year production run.  Note that sea ice fill is turned on (affects near coast ice fractions).  Note that WRF topo smoothing on the boundary is OFF.
* **NNA.4km.fC2LE4.2033.009** - 6/23/23.  June 1, 2033 CESM2LE 1071-004 initial conditions and atm/sst/ci forcing, -DCLWRFGHG with SSP370 CAMtr_vmr file, 30 year production run.  Note that sea ice fill is turned on (affects near coast ice fractions).  Note that WRF topo smoothing on the boundary is OFF.
* **NNA.4km.hC2LE7.1989.010** - 6/23/23.  June 1, 1989 CESM2LE 1131-007 initial conditions and atm/sst/ci forcing, -DCLWRFGHG with SSP370 CAMtr_vmr file, 30 year production run.  Note that sea ice fill is turned on (affects near coast ice fractions).  Note that WRF topo smoothing on the boundary is OFF.
* **NNA.4km.fC2LE7.2033.011** - 6/23/23.  June 1, 2033 CESM2LE 1131-007 initial conditions and atm/sst/ci forcing, -DCLWRFGHG with SSP370 CAMtr_vmr file, 30 year production run.  Note that sea ice fill is turned on (affects near coast ice fractions).  Note that WRF topo smoothing on the boundary is OFF.
* **NNA.4km.hC2LE9.1989.012** - 6/23/23.  June 1, 1989 CESM2LE 1171-009 initial conditions and atm/sst/ci forcing, -DCLWRFGHG with SSP370 CAMtr_vmr file, 30 year production run.  Note that sea ice fill is turned on (affects near coast ice fractions).  Note that WRF topo smoothing on the boundary is OFF.
* **NNA.4km.fC2LE9.2033.013** - 6/23/23.  June 1, 2033 CESM2LE 1171-009 initial conditions and atm/sst/ci forcing, -DCLWRFGHG with SSP370 CAMtr_vmr file, 30 year production run.  Note that sea ice fill is turned on (affects near coast ice fractions).  Note that WRF topo smoothing on the boundary is OFF.

## 12km

* **NNA.12km.hERA5.2012.001** - 5/19/22.  3 month historical test run from July, 1, 2012 using older "211220" wrf input data with base_temp=280.
* **NNA.12km.hERA5.2012.002** - 5/19/22.  3 month historical test run from July, 1, 2012 using newer "220518" wrf input data with base_temp=268.
* **NNA.12km.hERA5.2012.003** - 1/29/23.  1 month historical test run from July, 1, 2012 current code base, to establish baseline run vs test PGW run.  Topo smoothing on boundary is ON.
* **NNA.12km.fPGWa.2012.004** - 1/30/23.  1 month test run using modified met_em files (45 year delta with 2012 date) from July, 1, 2012 current code base with standard 2012 SST/Ice forcing.  Topo smoothing on boundary is OFF.
* **NNA.12km.fPGWa.2056.005** - 1/31/23.  1 month test run using modified met_em files (44 year delta with 2056 date) from July, 1, 2012 current code base with modified 2056 SST/Ice forcing.  Topo smoothing on boundary is OFF.
* **NNA.12km.hERA5.2012.006** - 2/12/23.  1 year historical test run from July, 1, 2012 current code base.  Topo smoothing on boundary is OFF.
* **NNA.12km.hERA5.2012.007** - 2/12/23.  1 month historical test run from July, 1, 2012 current code base.  Topo smoothing on boundary is OFF.  Uses OpenMP.
* **NNA.12km.fPGWa.2056.008** - 2/12/23.  1 month test run using modified met_em files (44 year delta with 2056 date) from July, 1, 2012 current code base with updated 230214 2056 SST/Ice forcing.  Topo smoothing on boundary is OFF.
* **NNA.12km.fPGWa.2056.009** - 2/24/23.  Same as NNA.12km.fPGWa.2056.008 with new ctsm initial condition and longer run. 1 year test run using modified met_em files (44 year delta with 2056 date) from July, 1, 2012 current code base with updated 230214 2056 SST/Ice forcing.  Topo smoothing on boundary is OFF.  CTSM initial condition PGW_high_init_hh_12km.clm2.r.2056-07-01-00000.nc.  Note that WRF block size is 14x8
* **NNA.12km.fPGWa.2056.010** - 2/24/23.  Same as NNA.12km.fPGWa.2056.009 but with OpenMP pe layout.
* **NNA.12km.fPGWa.2056.011** - 2/27/23.  Same as NNA.12km.fPGWa.2056.009 but different WRF pe count, MPI-only.
* **NNA.12km.fPGWa.2056.012** - 2/27/23.  Same as NNA.12km.fPGWa.2056.010 but with different WRF MPI-OpenMP pe count.
* **$\textcolor{pink}{\textsf{NNA.12km.fPGWa.2056.013}}$** - 3/2/23.  Same as NNA.12km.fPGWa.2056.009 but GHG compile/run in WRF, 230301 ocn/ice files.  WRF block size is 11x11.  Had WRF boundary forcing bugs and other setup issues.
* **$\textcolor{pink}{\textsf{NNA.12km.fPGWm.2056.014}}$** - 3/12/23.  Same as NNA.12km.fPGWa.2056.013 but median setup.  Uses median WRF bdy files, median SST/CI files, PGW_high_init_hh_12km.clm2.r.2056-07-01-00000.nc.  Had WRF boundary forcing bugs and other setup issues.
* **NNA.12km.fPGWh.2056.015** - 3/20/23.  NNA 12km high PGW test case with GHG compile/run in WRF, 230301 high ocn/ice files, CTSM 12km high ic, WRF bdy files 230319pgwh.  
* **NNA.12km.fPGWm.2056.016** - 3/20/23.  NNA 12km median PGW test case with GHG compile/run in WRF, 230301 ocn/ice files, CTSM 12km median ic, WRF bdy files 230319pgwm.  
* **NNA.12km.hASD1.2012.017** - 4/20/23.  NNA 12km run forced with CESM-LE2-1031.002 data plus hERA5 SST/CI and hERA5 2012 CTSM IC.  Run on gust.
* **NNA.12km.hASD1.2012.018** - 5/3/23.  NNA 12km run forced with CESM-LE2-1031.002 data plus hERA5 SST and ASD 1031.002 CI.  This is not useful.  Run on gust.
* **NNA.12km.hC2LE2.2012.019** - 5/25/23.  NNA 12km run forced with CESM-LE2-1031.002 atm and SST/SIC data.  Uses CTSM 12km ERA5 IC.  Run on gust.
* **NNA.12km.hC2LE2.2012.020** - 6/9/23.  NNA 12km run forced with CESM-LE2-1031.002 atm and SST/SIC data with first version of Q bias correction applied to CESM2-LE raw data.  Uses CTSM 12km ERA5 IC.  Run on derecho.