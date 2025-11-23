# Getting Started


# Gxsm4's native NetCDF Data Storage
Gxsm is using NetCDF (.nc) as it's native data storage. 
https://docs.unidata.ucar.edu/netcdf-c/current/index.html

NetCDF is open and various data analysis tool do support direct NetCDF data read/import. This includes Python and Matlab to meting a few.
And this HDF (includes NetCDF4) web based viewer: https://hdfviewer.com/

Gxsm's stores images (but up to 4d) and all info/parameters including a full hardware state "snap shot" to NetCDF variables.
You can use Gxsm4's own build in NetCDF data viewer to lookup every value stored. Open the file and in the Scan View open the side pane and go to the NetCDF tab as shown here:

<img width="350" alt="Screenshot From 2025-11-22 19-57-46" src="https://github.com/user-attachments/assets/b40b0a84-3517-48b4-950a-313d85e09138" />

A header with Gxsm4 version and details about used hardware (if any) is followed by various dimension variables required for any array like data sets following. 

The most basic required informations about a SPM image are:
dimx, dimy (number points in X and Y),
time (time dimension in case of movie data, number time frames.) = 1 for a single image
value (value dimension in case of an extra dimension for any varying parameter is used, normally none and = 1).

Further dimx, dimy, value contain index to X/Y/Value mapping lookups to determine the coordinates in world units along with the offsetx/y parameters and data set rotation angle give as alpha.

dx,dy (data point spacing)
dz data scale to unit factor. Data in FloatField has the unit as of dz after multiplication with dz:

FloatField[time, value, dimy, dimx]: Raw data values as provided from hardware, no particular unit until multiplied by dz.
IMPORTANT: While float field contains the unit attributes, this assumes multiplication with dz for correct scale.

Further rangex and rangey for scan size. Base unit here is Angstroems, but the unit may differ and is provided via attributes Info, label, var_unit, unit (holding Gxsm's internal unit identifier, see also https://github.com/pyzahl/Gxsm4/blob/master/core-source/gxsm_global.cpp )

rangez is usually irrelevant, but it contains the data unit. To compute the value in the correct unit the unit-less data in FloatField.

<img width="350" alt="Screenshot From 2025-11-22 19-59-57" src="https://github.com/user-attachments/assets/29eced82-cfd3-4929-9ee8-eb30d38b0570" />

<img width="600" alt="Screenshot From 2025-11-22 19-59-18" src="https://github.com/user-attachments/assets/29dcf4d0-3370-47a0-a236-7c2c50ccf627" />

Further SPM specific parameters like Bias, Setpoints, etc. are provided via hardware specific parameter attachments and names differ between hardware generations. Examples for latest RPSPMC:

Bias is stored in "JSON_RedPACPALL_SPMC_BIAS"
and 
the STM current setpoint for the Z-Servo (Feedback) can be found via "JSON_RedPACPALL_SPMC_Z_SERVO_SETPOINT".





