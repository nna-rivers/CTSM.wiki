
### Create scrip grid file from WRF grid file

- cd /glade/work/tcraig/NNA/newgrid
- edit WRF2Scrip.F90 "input settings" section
```
          grid_name     = 'nna12a, NNA 12km Grid', &`
          `user_date     = 'T. Craig, Nov 2, 2020', &`
          `history       = 'Initial NNA Alaska 12km grid', &`
          `grid_file_in  = '/glade/work/anewman/oconus/alaska/wrf/static/rasm/ctsm_land_12km.nc',`
 `&  ! WRF grid`
          `grid_file_out = 'nna12a_201105.nc'   ! Scrip output grid
```
- ./go.WRF2Scrip.csh to compile
- ./WRF2Scrip to run
- creates scrip grid file (ie. nna12a_201105.nc)

