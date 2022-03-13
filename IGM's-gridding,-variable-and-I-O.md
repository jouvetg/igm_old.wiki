# Gridding

IGM works with horizontal 2D regular grids (with same cell spacing in x and y), many IGM's variables on this grid (values are defined at the center of each cell). 

# Variables

Whenever this is possible, IGM adopts the convention name of [PISM](https://pism-docs.org). Here is a minimal list of key variables:

| Variable names |     Shape        | Description                       |
| :------------  | :-------------   | :-------------                    |
| x,y            | (nx)             |  Coordinates vectors              |
| thk            | (ny)             |  Ice thickness                    |
| topg           | (ny,nx)          |  Basal topography (or bedrock)    |
| usurf          | (ny,nx)          |  Surface topography               |
| smb            | (ny,nx)          |  Surface Mass Balance             |
| ubar           | (ny,nx)          |  x- depth-average velocity of ice |
| vbar           | (ny,nx)          |  y- depth-average velocity of ice |
| velbar_mag     | (ny,nx)          |  magnitude of (ubar,vbar)         |
| uvelsurf       | (ny,nx)          |  x- surface velocity of ice       |
| vvelsurf       | (ny,nx)          |  y- surface velocity of ice       |
| velsurf_mag    | (ny,nx)          |  magnitude of (uvelsurf,vvelsurf) |

# Input / Output

The preferred and default format for I/O in IGM is NetCDF file. We now shortly describe the input and output files in turn.

- You must provide a file (default name: geology.nc) that contains input data (i.e., initial ice surface and ice thickness) defined on a regular grid, which is kept in IGM for any computations. Note that any additional gridded variables (e.g., called myfield) passed in the input will automatically be converted as a TF Tensor, and be accessible and modifiable as igm.my field

- IGM records snapshot outputs at regular time intervals (frequency defined by --tsave), with a customized series of variables (which can be customized changing --vars_to_save) in an output NetCDF file (default: ex.nc). IGM also records time series variables such as glaciate areas or ice volume.

Note that the [NCO](http://nco.sourceforge.net/) toolkit permits easy operations in command lines, e.g.

       ncks -x -v thk file.nc file.nc              # this removes the variable 'thk' from file.nc
       ncks -v usurf file.nc file.nc               # this extracts the variable usurf from file.nc
       ncap2 -h -O -s 'thk=0*thk' file.nc file.nc  # this does operations on file.nc, here force zero thk
       ncrename -v apc,strflowctrl file.nc         # this renames varible apc to strflowctrl in file.nc