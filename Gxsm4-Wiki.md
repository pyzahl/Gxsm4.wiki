# Getting Started
See Gxsm4 git main page ([README.md](https://github.com/pyzahl/Gxsm4/blob/master/README.md)).

# Gxsm4's native NetCDF Data Storage Format
Gxsm is using NetCDF (.nc) as its native data storage format. 
https://docs.unidata.ucar.edu/netcdf-c/current/index.html

NetCDF is free and open, and various data analysis tools do support direct NetCDF data read/import.
This includes Python and Matlab to mention a few.
You may also use this HDF (includes NetCDF4) web based viewer: https://hdfviewer.com/

_FYI: When you "save as netCDF4" using the netcdf4 library, you are essentially saving an HDF5 file that adheres to the netCDF data model and conventions. This approach offers a simpler, standardized API while leveraging the performance and advanced features (like compression and parallel I/O) of the underlying HDF5 library._

Gxsm stores images (up to 4d) and all info/parameters including a full hardware state "snap shot" to NetCDF variables.
Each data/scan channel is stored to a individual nc file, the advantage is to have automate thumbnailing and quick visuals in any file browser for all channel, plus easy data management.

You can use Gxsm4's own built-in customized NetCDF data viewer to lookup every value stored. Customized: it looks for assigned units and does according value formattings.
Open the file and in the Scan View, open the side pane and go to the NetCDF tab as shown here with key paramaters checked:

<img width="500" alt="Screenshot From 2025-11-23 21-19-43" src="https://github.com/user-attachments/assets/8eed5de1-a0c1-41ea-98b5-bae09a3d1ad9" />
<img width="500" alt="Screenshot From 2025-11-23 21-04-39" src="https://github.com/user-attachments/assets/8fe239ef-56b7-49fa-b197-0d0c958cf849" />
<img width="500" alt="Screenshot From 2025-11-23 21-05-57" src="https://github.com/user-attachments/assets/4c582916-de15-4225-a0db-8d1b9b8c3067" />
<img width="500" alt="Screenshot From 2025-11-23 21-07-08" src="https://github.com/user-attachments/assets/a5d90494-0313-44f7-ad19-c3b7074e18e0" />

A global attributes contain Gxsm4 version and details about used hardware (if any).
The next important section all the dimension variables required for any array like data set. 

The most basic required information about a SPM image are:

### Dimensions

* **_dimx_**, **_dimy_**: number points in X and Y
* **_time_**: time dimension in case of movie data, number time frames. = 1 for a single image
* **_value_**: value dimension in case of an extra dimension for any varying parameter is used, normally none and = 1.

### Values
* **dimx**[**_dimx_**], **dimy**[**_dimy_**]: arrays containing index to X/Y/Value mapping as lookups to determine the coordinates in real-world units. Transformation to world coordinates: Apply data set rotation angle given by **alpha** around image center and add the **offsetx**, **offsety** parameters to get final world coordinates.
* **dx**,**dy**: data point spacing
* **dz**: data scale to unit factor. Data in **FloatField** has the unit as of **dz** after multiplication with **dz**.
* **alpha**: image rotation around center
* **FloatField**[**_time_**, **_value_**, **_dimy_**, **_dimx_**]: Raw data values as provided from hardware, no particular unit until multiplied by dz. **IMPORTANT**: While **FloatField** contains the unit attributes, this assumes multiplication with **dz** for the correct scale. Top left is index [0,0,0,0].
* NOTE: all newer Gxsm HwI/hardware is using Floating Point precision for image data storage (**FloatField**). However, Gxsm is capable manging all basic C types as native data storage (in memory) and will store data historically in differntly named "Data" arrays, for example from very old hardware, or very old nc files you will find other 4 dim objects instead like **H**, **Intensity**, **DoubelField**, ... Or after data processing actions Gxsm->Math... particular Gxsm->Transform allows data conversions. See section below for details.
* **rangex**, **rangey**: the scan range or image size. Base units here are Angstroems, but the unit may differ in future and is provided via attributes Info, label, var_unit, unit (holding Gxsm's internal unit identifier, see also https://github.com/pyzahl/Gxsm4/blob/master/core-source/gxsm_global.cpp )
* **rangez**: is irrelevant for 2d data sets, but it contains the **FloatField**'s assigned "Z" unit used by Gxsm. To compute the value in the correct units the unit-less data in **FloatField** must be scaled by dz.

### Recommended calculation for "Z" values from **FloatField** to get correct value in units:

Z-Unit  = get_attr_or_None(f['rangez'], 'unit') ;  contains a Gxsm unit-id, for example 'AA' for Angstroems, but mostly Si units with scale prefix like 'mV', 'nm', 's' or 'sec', 'nA', 'pA', 'Hz', 'deg' for angles in 360 scale, etc.

Alternative check if the attrib 'var_unit' is set, it contains a unit symbol for printing and may be UTF encoded for 'Å', '°', 'μV', 'mV', 'nm', etc.

z-Value in Z-Units := FloatField[] * **dz**

### Basic SPM paramaters

Further SPM specific parameters like Bias, Setpoints, etc. are provided via hardware specific parameter attachments and names differ between hardware generations. Examples for latest RPSPMC:

Actual output DAC value of the Bias is stored in **JSON_RedPACPALL_SPMC_BIAS**
and 
the STM current setpoint for the Z-Servo (Feedback) can be found via **JSON_RedPACPALL_SPMC_Z_SERVO_SETPOINT**.

While the user provided values (may be scaled according to Gxsm preferences in case of gains, etc.) are stored also (RPSPMC) as shown in the last image as for example:

* **rpspmc_hwi_Bias**: Bias Voltage
* **rpspmc_hwi_Z_Servo_SetPoint**: (STM: Current, else may be some voltage for linear servo mode in classic AFM mode) Setpoint
* **rpspmc_hwi_Z_Servo_CZ_SetPoint**: Const Z Setpoint
* **rpspmc_hwi_Z_Servo_FLevel**: in Const Z Mode: max. Current/Z_Servo_SetPoint before transitioning into normal regulation "above" Const Z Setpoint

## Other data type variable names than FloatField

Besides the default modern hardware **FloatField** (C float) for image data Gxsm also handles the following, particular very old Gxsm .nc data files may contain:

* **H**[**_time_**, **_value_**, **_dimy_**, **_dimx_**]: SHORT data field. Used by Xxsm, Gxsm2, classic and very old hardware SR1-STD, Innovative DSP/STM data
* **FloatField**[**_time_**, **_value_**, **_dimy_**, **_dimx_**]: FLOAT, default for MK2/3 HwI, RPSPMC
* **DoubleField**[**_time_**, **_value_**, **_dimy_**, **_dimx_**]: DOUBLE, after some math or data transform operations
* **ByteField**[**_time_**, **_value_**, **_dimy_**, **_dimx_**]: BYTE, after some math or data transform operations
* **Intensity**[**_time_**, **_value_**, **_dimy_**, **_dimx_**]: ULONG, 64bit Unsigned Int default for SPALEED-D2D, Counting data
* **ComplexDoubleField**[**_time_**, **_value_**, **_dimy_**, **_dimx_**]: DOUBLE[2] after some math, example: result of FFT processing; **_value_**=2 for Re, Im
* **RGBA_ByteField**[**_time_**, **_value_**, **_dimy_**, **_dimx_**]: BYTE[4] is Gxsm's native color data format; **_value_**=4 for RGBA


Here is the Gxsm4 C code checking for all possible data sets:
~~~
                // try Topo Scan
                netCDF::NcVar Data = nc.getVar("H"); // try origial historic image data var name

                if (! Data.isNull ())
                        main_get_gapp ()->progress_info_set_bar_text ("Historic SHORT type data", 2), progress_info << "DataVar: >H<" << std::endl, zdata_typ=ZD_SHORT;
                else if (! (Data = nc.getVar("Intensity")).isNull ()) // try Diffract Scan data, aka D2D
                        main_get_gapp ()->progress_info_set_bar_text ("Type LONG", 2), progress_info << "DataVar: >Intensity<" << std::endl, zdata_typ=ZD_LONG; // used by "Intensity" -- diffraction counts
                else if (! (Data = nc.getVar("FloatField")).isNull ()) // try Float Data, all new hardware uses Float Type
                 	main_get_gapp ()->progress_info_set_bar_text ("Type FLOAT", 2), progress_info << "DataVar: >FloatField<" << std::endl, zdata_typ=ZD_FLOAT;
                else if (! (Data = nc.getVar("DoubleField")).isNull ()) // try Double Data
                 	main_get_gapp ()->progress_info_set_bar_text ("Type DOUBLE", 2), progress_info << "DataVar: >DoubleField<" << std::endl, zdata_typ=ZD_DOUBLE;
                else if (! (Data = nc.getVar("ByteField")).isNull ())        // Try Byte
                        main_get_gapp ()->progress_info_set_bar_text ("Type BYTE", 2), progress_info << "DataVar: >ByteField<" << std::endl, zdata_typ=ZD_BYTE;
                else if (! (Data = nc.getVar("ComplexDoubleField")).isNull ()) // Try Complex
                        main_get_gapp ()->progress_info_set_bar_text ("Type COMPLEX", 2), progress_info << "DataVar: >ComplexDoubleField<" << std::endl, zdata_typ=ZD_COMPLEX;
                else if (! (Data = nc.getVar("RGBA_ByteField")).isNull ()) // Try RGBA Byte / Color Image Type
                        main_get_gapp ()->progress_info_set_bar_text ("Type RGBA", 2), progress_info << "DataVar: >RGBA ByteField<" << std::endl, zdata_typ=ZD_RGBA;
                else { // failed looking for Gxsm data!!
~~~

# Test Data in latest NetCDF format

With installed Gxsm4 any Linux file browser (Thunar, Nautilus, ..) will auto-thumbnail Gxsm .nc files like this:
<img width="400" alt="image" src="https://github.com/user-attachments/assets/15c0f867-ccf0-4db5-89a0-321ae7eb5f04" />

A those example data files are provided here with a example pdf export for the Topo (STM) channel using Gxsm's build in Scan->File->Save Drawing (pdf, svg, png) function with Legend/Scalebar enabled:

https://github.com/pyzahl/Gxsm4/tree/master/thumbnailers/test-data


# Example 1
Shown are selected basic parameters only:
~~~
netcdf STM0815-Xp-Current {
dimensions:
	time = 1 ;
	value = 1 ;
	dimy = 1000 ;
	dimx = 1000 ;
	...
variables:
	float FloatField(time, value, dimy, dimx) ;
		FloatField:long_name = "FLOAT: single precision floating point data field" ;
		FloatField:var_units_hint = "raw DAC/Volts/FPGA raw/counter/... values of multi dimensional data field. The data Unit is defined when multipling by dz and using the dz unit." ;
		FloatField:Info = "The value for Current is 0.551496 nA.\nNOTE: This is the final Unit after scaling by dz. Test/Reference value given here is at index (0,0,0,0) * dz." ;
		FloatField:label = "Current" ;
		FloatField:var_unit = "nA" ;
		FloatField:unit = "nA" ;
		FloatField:ZLabel = "Current" ;
		FloatField:unit_x_dz = "nA" ;
		FloatField:ZSrcUnit = "nA" ;
	double time(time) ;
		time:long_name = "Time since reftime (actual time scanning) or other virtual in time changeing parameter" ;
		time:short_name = "Scan Time" ;
		time:dimension_unit_info = "actual data dimension for SrcType in time element dimension" ;
		time:label = "Time" ;
		time:unit = "s" ;
	float value(value) ;
		value:long_name = "Image Layers of SrcType at Values" ;
		value:label = "Volt" ;
		value:unit = "V" ;
		value:Info = "The value for Volt is 0 V.\nLookup Value Dimension index to Value" ;
		value:var_unit = "V" ;
		value:unitSymbol = "V" ;
	float dimx(dimx) ;
		dimx:long_name = "# Pixels in X, contains X-Pos Lookup" ;
		dimx:extra_info = "X-Lookup without offset" ;
		dimx:Info = "NOTE: This length value is always stored in Angstroems.\nThe value for L is -200 Å in the user preferred display unit." ;
		dimx:label = "L" ;
		dimx:var_unit = "Å" ;
		dimx:unit = "AA" ;
	float dimy(dimy) ;
		dimy:long_name = "# Pixels in Y, contains Y-Pos Lookup" ;
		dimy:extra_info = "Y-Lookup without offset" ;
		dimy:Info = "NOTE: This length value is always stored in Angstroems.\nThe value for L is 200 Å in the user preferred display unit." ;
		dimy:label = "L" ;
		dimy:var_unit = "Å" ;
		dimy:unit = "AA" ;
	double rangex ;
		rangex:Info = "NOTE: This length value is always stored in Angstroems.\nThe value for L is 400 Å in the user preferred display unit." ;
		rangex:label = "L" ;
		rangex:var_unit = "Å" ;
		rangex:unit = "AA" ;
	double rangey ;
		rangey:Info = "NOTE: This length value is always stored in Angstroems.\nThe value for L is 400 Å in the user preferred display unit." ;
		rangey:label = "L" ;
		rangey:var_unit = "Å" ;
		rangey:unit = "AA" ;
	double rangez ;
		rangez:Info = "The value for Current is 1000 nA." ;
		rangez:label = "Current" ;
		rangez:var_unit = "nA" ;
		rangez:unit = "nA" ;
	double dx ;
		dx:Info = "NOTE: This length value is always stored in Angstroems.\nThe value for L is 1 Å in the user preferred display unit." ;
		dx:label = "L" ;
		dx:var_unit = "Å" ;
		dx:unit = "AA" ;
	double dy ;
		dy:Info = "NOTE: This length value is always stored in Angstroems.\nThe value for L is 57.1429 Å in the user preferred display unit." ;
		dy:label = "L" ;
		dy:var_unit = "Å" ;
		dy:unit = "AA" ;
	double dz ;
		dz:Info = "The value for Current is 1 nA." ;
		dz:label = "Current" ;
		dz:var_unit = "nA" ;
		dz:unit = "nA" ;
	double offsetx ;
		offsetx:Info = "NOTE: This length value is always stored in Angstroems.\nThe value for L is 2000 Å in the user preferred display unit." ;
		offsetx:label = "L" ;
		offsetx:var_unit = "Å" ;
		offsetx:unit = "AA" ;
	double offsety ;
		offsety:Info = "NOTE: This length value is always stored in Angstroems.\nThe value for L is -1000 Å in the user preferred display unit." ;
		offsety:label = "L" ;
		offsety:var_unit = "Å" ;
		offsety:unit = "AA" ;
	double alpha ;
		alpha:unit = "Grad" ;
 		alpha:label = "Rotation" ;

	double JSON_RedPACPALL_SPMC_BIAS ;
                JSON_RedPACPALL_SPMC_BIAS:long_name = "JSON_RedPACPALL_SPMC_BIAS" ;
                JSON_RedPACPALL_SPMC_BIAS:short_name = "SPMC_BIAS" ;
                JSON_RedPACPALL_SPMC_BIAS:var_unit = "V" ;

        double JSON_RedPACPALL_SPMC_BIAS_MONITOR ;
                JSON_RedPACPALL_SPMC_BIAS_MONITOR:long_name = "JSON_RedPACPALL_SPMC_BIAS_MONITOR" ;
                JSON_RedPACPALL_SPMC_BIAS_MONITOR:short_name = "SPMC_BIAS_MONITOR" ;
                JSON_RedPACPALL_SPMC_BIAS_MONITOR:var_unit = "V" ;
  
data:

 FloatField =
  0.5514958, 0.5514981, 0.5514992, 0.5514982, 0.5514983, 0.5514987, ...
  0.5514995, 0.5514987, 0.5514987, 0.5514987, 0.5514979, 0.5514984, ...
  ...;

 time = 2 ;

 value = 0 ;

 dimx = -200, -199.5, ... ;

 dimy = 200, 199.5, ... ;

 ...

 rangex = 400 ;

 rangey = 400 ;

 rangez = 1000 ;

 dx = 57.1428571428571 ;

 dy = 57.1428571428571 ;

 dz = 1 ;

 ...
 
 offsetx = 2000 ;

 offsety = -1000 ;

 alpha = 0 ;

 ...

 JSON_RedPACPALL_SPMC_ALPHA = 0 ;

 JSON_RedPACPALL_SPMC_BIAS_MONITOR = 2 ;

 JSON_RedPACPALL_SPMC_BIAS = 2 ;

 JSON_RedPACPALL_SPMC_SET_SCANPOS_X = 0 ;

 JSON_RedPACPALL_SPMC_SET_SCANPOS_Y = 0 ;

 JSON_RedPACPALL_SPMC_SET_OFFSET_X = 1.999998 ;

 JSON_RedPACPALL_SPMC_SET_OFFSET_Y = -0.999999 ;

 ...
}
~~~

# Example 2
Complete Gxsm4 NC file (RPSPMC connected). Using the ncdump utility:
~~~
netcdf STM0815-Xp-Current {
dimensions:
	time = 1 ;
	value = 1 ;
	dimy = 8 ;
	dimx = 8 ;
	reftime = 40 ;
	comment = 53 ;
	title = 14 ;
	type = 8 ;
	username = 6 ;
	dateofscan = 26 ;
	basename = 58 ;
	LInfo_dim_ti = 1 ;
	LInfo_dim_v = 1 ;
	LInfo_dim_k = 11 ;
	LInfo_dim_des = 38 ;
	LInfo_dim_fmt = 16 ;
	LInfo_dim_fmo = 12 ;
	LInfo_dim_val = 2 ;
	spm_scancontrol_dim = 8 ;
	extra_scan_info_dim = 20 ;
variables:
	float FloatField(time, value, dimy, dimx) ;
		FloatField:long_name = "FLOAT: single precision floating point data field" ;
		FloatField:var_units_hint = "raw DAC/Volts/FPGA raw/counter/... values of multi dimensional data field. The data Unit is defined when multipling by dz and using the dz unit." ;
		FloatField:Info = "The value for Current is 0.551496 nA.\nNOTE: This is the final Unit after scaling by dz. Test/Reference value given here is at index (0,0,0,0) * dz." ;
		FloatField:label = "Current" ;
		FloatField:var_unit = "nA" ;
		FloatField:unit = "nA" ;
		FloatField:ZLabel = "Current" ;
		FloatField:unit_x_dz = "nA" ;
		FloatField:ZSrcUnit = "nA" ;
	double time(time) ;
		time:long_name = "Time since reftime (actual time scanning) or other virtual in time changeing parameter" ;
		time:short_name = "Scan Time" ;
		time:dimension_unit_info = "actual data dimension for SrcType in time element dimension" ;
		time:label = "Time" ;
		time:unit = "s" ;
	float value(value) ;
		value:long_name = "Image Layers of SrcType at Values" ;
		value:label = "Volt" ;
		value:unit = "V" ;
		value:Info = "The value for Volt is 0 V.\nLookup Value Dimension index to Value" ;
		value:var_unit = "V" ;
		value:unitSymbol = "V" ;
	float dimx(dimx) ;
		dimx:long_name = "# Pixels in X, contains X-Pos Lookup" ;
		dimx:extra_info = "X-Lookup without offset" ;
		dimx:Info = "NOTE: This length value is always stored in Angstroems.\nThe value for L is -200 Å in the user preferred display unit." ;
		dimx:label = "L" ;
		dimx:var_unit = "Å" ;
		dimx:unit = "AA" ;
	float dimy(dimy) ;
		dimy:long_name = "# Pixels in Y, contains Y-Pos Lookup" ;
		dimy:extra_info = "Y-Lookup without offset" ;
		dimy:Info = "NOTE: This length value is always stored in Angstroems.\nThe value for L is 200 Å in the user preferred display unit." ;
		dimy:label = "L" ;
		dimy:var_unit = "Å" ;
		dimy:unit = "AA" ;
	char reftime(reftime) ;
		reftime:long_name = "Reference time, i.e. Scan Start" ;
		reftime:unit = "date string" ;
	char comment(comment) ;
	char title(title) ;
	char type(type) ;
	char username(username) ;
	char dateofscan(dateofscan) ;
	double rangex ;
		rangex:Info = "NOTE: This length value is always stored in Angstroems.\nThe value for L is 400 Å in the user preferred display unit." ;
		rangex:label = "L" ;
		rangex:var_unit = "Å" ;
		rangex:unit = "AA" ;
	double rangey ;
		rangey:Info = "NOTE: This length value is always stored in Angstroems.\nThe value for L is 400 Å in the user preferred display unit." ;
		rangey:label = "L" ;
		rangey:var_unit = "Å" ;
		rangey:unit = "AA" ;
	double rangez ;
		rangez:Info = "The value for Current is 1000 nA." ;
		rangez:label = "Current" ;
		rangez:var_unit = "nA" ;
		rangez:unit = "nA" ;
	double dx ;
		dx:Info = "NOTE: This length value is always stored in Angstroems.\nThe value for L is 1 Å in the user preferred display unit." ;
		dx:label = "L" ;
		dx:var_unit = "Å" ;
		dx:unit = "AA" ;
	double dy ;
		dy:Info = "NOTE: This length value is always stored in Angstroems.\nThe value for L is 57.1429 Å in the user preferred display unit." ;
		dy:label = "L" ;
		dy:var_unit = "Å" ;
		dy:unit = "AA" ;
	double dz ;
		dz:Info = "The value for Current is 1 nA." ;
		dz:label = "Current" ;
		dz:var_unit = "nA" ;
		dz:unit = "nA" ;
	double opt_xpiezo_av ;
		opt_xpiezo_av:type = "pure optional information, not used by Gxsm for any scaling after the fact. For the records only" ;
		opt_xpiezo_av:label = "Configured X Piezo Sensitivity" ;
		opt_xpiezo_av:unit = "Ang/V" ;
	double opt_ypiezo_av ;
		opt_ypiezo_av:type = "pure optional information, not used by Gxsm for any scaling after the fact. For the records only" ;
		opt_ypiezo_av:label = "Configured Y Piezo Sensitivity" ;
		opt_ypiezo_av:unit = "Ang/V" ;
	double opt_zpiezo_av ;
		opt_zpiezo_av:type = "pure optional information, not used by Gxsm for any scaling after the fact. For the records only" ;
		opt_zpiezo_av:label = "Configured Z Piezo Sensitivity" ;
		opt_zpiezo_av:unit = "Ang/V" ;
	double offsetx ;
		offsetx:Info = "NOTE: This length value is always stored in Angstroems.\nThe value for L is 2000 Å in the user preferred display unit." ;
		offsetx:label = "L" ;
		offsetx:var_unit = "Å" ;
		offsetx:unit = "AA" ;
	double offsety ;
		offsety:Info = "NOTE: This length value is always stored in Angstroems.\nThe value for L is -1000 Å in the user preferred display unit." ;
		offsety:label = "L" ;
		offsety:var_unit = "Å" ;
		offsety:unit = "AA" ;
	double alpha ;
		alpha:unit = "Grad" ;
		alpha:label = "Rotation" ;
	double contrast ;
	double bright ;
	double vrange_z ;
		vrange_z:long_name = "View Range Z" ;
		vrange_z:Info = "The value for Current is 9.02177e-05 nA." ;
		vrange_z:label = "Current" ;
		vrange_z:var_unit = "nA" ;
		vrange_z:unit = "nA" ;
	double voffset_z ;
		voffset_z:long_name = "View Offset Z" ;
		voffset_z:Info = "The value for Current is 0 nA." ;
		voffset_z:label = "Current" ;
		voffset_z:var_unit = "nA" ;
		voffset_z:unit = "nA" ;
	int64 t_start ;
		t_start:unit = "s" ;
		t_start:label = "Scan Start Time in Unix time (seconds sice 00:00:00 UTC on 1 January 1970)" ;
	int64 t_end ;
		t_end:unit = "s" ;
		t_end:label = "Scan Stop/End Time in Unix time (seconds sice 00:00:00 UTC on 1 January 1970)" ;
	int64 viewmode ;
		viewmode:long_name = "last viewmode flag" ;
	char basename(basename) ;
	char LInfo_dsc(LInfo_dim_ti, LInfo_dim_v, LInfo_dim_k, LInfo_dim_des) ;
		LInfo_dsc:long_name = "Layer Information Description" ;
	char LInfo_fmt(LInfo_dim_ti, LInfo_dim_v, LInfo_dim_k, LInfo_dim_fmt) ;
		LInfo_fmt:long_name = "Layer Information full Format String" ;
	char LInfo_fmo(LInfo_dim_ti, LInfo_dim_v, LInfo_dim_k, LInfo_dim_fmo) ;
		LInfo_fmo:long_name = "Layer Information short (OSD) Format String" ;
	double LInfo_values(LInfo_dim_ti, LInfo_dim_v, LInfo_dim_k, LInfo_dim_val) ;
		LInfo_values:long_name = "Layer Information Values" ;
		LInfo_values:extra_info = "to be formated by fprint using LInfo_format or LInfo_format_osd" ;
	char spm_scancontrol(spm_scancontrol_dim) ;
		spm_scancontrol:long_name = "spm_scancontrol: scan direction" ;
	char extra_scan_info(extra_scan_info_dim) ;
		extra_scan_info:long_name = "extra scan information" ;
	double JSON_RedPACPALL_DC_OFFSET ;
		JSON_RedPACPALL_DC_OFFSET:long_name = "JSON_RedPACPALL_DC_OFFSET" ;
		JSON_RedPACPALL_DC_OFFSET:short_name = "DC_OFFSET" ;
		JSON_RedPACPALL_DC_OFFSET:var_unit = "mV" ;
	double JSON_RedPACPALL_CPU_LOAD ;
		JSON_RedPACPALL_CPU_LOAD:long_name = "JSON_RedPACPALL_CPU_LOAD" ;
		JSON_RedPACPALL_CPU_LOAD:short_name = "CPU_LOAD" ;
		JSON_RedPACPALL_CPU_LOAD:var_unit = "PC" ;
	double JSON_RedPACPALL_COUNTER ;
		JSON_RedPACPALL_COUNTER:long_name = "JSON_RedPACPALL_COUNTER" ;
		JSON_RedPACPALL_COUNTER:short_name = "COUNTER" ;
		JSON_RedPACPALL_COUNTER:var_unit = "1" ;
	double JSON_RedPACPALL_FREE_RAM ;
		JSON_RedPACPALL_FREE_RAM:long_name = "JSON_RedPACPALL_FREE_RAM" ;
		JSON_RedPACPALL_FREE_RAM:short_name = "FREE_RAM" ;
		JSON_RedPACPALL_FREE_RAM:var_unit = "MB" ;
	double JSON_RedPACPALL_EXEC_MONITOR ;
		JSON_RedPACPALL_EXEC_MONITOR:long_name = "JSON_RedPACPALL_EXEC_MONITOR" ;
		JSON_RedPACPALL_EXEC_MONITOR:short_name = "EXEC_MONITOR" ;
		JSON_RedPACPALL_EXEC_MONITOR:var_unit = "mV" ;
	double JSON_RedPACPALL_DDS_FREQ_MONITOR ;
		JSON_RedPACPALL_DDS_FREQ_MONITOR:long_name = "JSON_RedPACPALL_DDS_FREQ_MONITOR" ;
		JSON_RedPACPALL_DDS_FREQ_MONITOR:short_name = "DDS_FREQ_MONITOR" ;
		JSON_RedPACPALL_DDS_FREQ_MONITOR:var_unit = "Hz" ;
	double JSON_RedPACPALL_VOLUME_MONITOR ;
		JSON_RedPACPALL_VOLUME_MONITOR:long_name = "JSON_RedPACPALL_VOLUME_MONITOR" ;
		JSON_RedPACPALL_VOLUME_MONITOR:short_name = "VOLUME_MONITOR" ;
		JSON_RedPACPALL_VOLUME_MONITOR:var_unit = "mV" ;
	double JSON_RedPACPALL_PHASE_MONITOR ;
		JSON_RedPACPALL_PHASE_MONITOR:long_name = "JSON_RedPACPALL_PHASE_MONITOR" ;
		JSON_RedPACPALL_PHASE_MONITOR:short_name = "PHASE_MONITOR" ;
		JSON_RedPACPALL_PHASE_MONITOR:var_unit = "deg" ;
	double JSON_RedPACPALL_DFREQ_MONITOR ;
		JSON_RedPACPALL_DFREQ_MONITOR:long_name = "JSON_RedPACPALL_DFREQ_MONITOR" ;
		JSON_RedPACPALL_DFREQ_MONITOR:short_name = "DFREQ_MONITOR" ;
		JSON_RedPACPALL_DFREQ_MONITOR:var_unit = "Hz" ;
	double JSON_RedPACPALL_CONTROL_DFREQ_MONITOR ;
		JSON_RedPACPALL_CONTROL_DFREQ_MONITOR:long_name = "JSON_RedPACPALL_CONTROL_DFREQ_MONITOR" ;
		JSON_RedPACPALL_CONTROL_DFREQ_MONITOR:short_name = "CONTROL_DFREQ_MONITOR" ;
		JSON_RedPACPALL_CONTROL_DFREQ_MONITOR:var_unit = "mV1" ;
	double JSON_RedPACPALL_PARAMETER_PERIOD ;
		JSON_RedPACPALL_PARAMETER_PERIOD:long_name = "JSON_RedPACPALL_PARAMETER_PERIOD" ;
		JSON_RedPACPALL_PARAMETER_PERIOD:short_name = "PARAMETER_PERIOD" ;
		JSON_RedPACPALL_PARAMETER_PERIOD:var_unit = "ms" ;
	double JSON_RedPACPALL_SIGNAL_PERIOD ;
		JSON_RedPACPALL_SIGNAL_PERIOD:long_name = "JSON_RedPACPALL_SIGNAL_PERIOD" ;
		JSON_RedPACPALL_SIGNAL_PERIOD:short_name = "SIGNAL_PERIOD" ;
		JSON_RedPACPALL_SIGNAL_PERIOD:var_unit = "ms" ;
	double JSON_RedPACPALL_BRAM_WRITE_ADR ;
		JSON_RedPACPALL_BRAM_WRITE_ADR:long_name = "JSON_RedPACPALL_BRAM_WRITE_ADR" ;
		JSON_RedPACPALL_BRAM_WRITE_ADR:short_name = "BRAM_WRITE_ADR" ;
		JSON_RedPACPALL_BRAM_WRITE_ADR:var_unit = "1" ;
	double JSON_RedPACPALL_BRAM_SAMPLE_POS ;
		JSON_RedPACPALL_BRAM_SAMPLE_POS:long_name = "JSON_RedPACPALL_BRAM_SAMPLE_POS" ;
		JSON_RedPACPALL_BRAM_SAMPLE_POS:short_name = "BRAM_SAMPLE_POS" ;
		JSON_RedPACPALL_BRAM_SAMPLE_POS:var_unit = "1" ;
	double JSON_RedPACPALL_BRAM_FINISHED ;
		JSON_RedPACPALL_BRAM_FINISHED:long_name = "JSON_RedPACPALL_BRAM_FINISHED" ;
		JSON_RedPACPALL_BRAM_FINISHED:short_name = "BRAM_FINISHED" ;
		JSON_RedPACPALL_BRAM_FINISHED:var_unit = "1" ;
	double JSON_RedPACPALL_SHR_DEC_DATA ;
		JSON_RedPACPALL_SHR_DEC_DATA:long_name = "JSON_RedPACPALL_SHR_DEC_DATA" ;
		JSON_RedPACPALL_SHR_DEC_DATA:short_name = "SHR_DEC_DATA" ;
		JSON_RedPACPALL_SHR_DEC_DATA:var_unit = "1" ;
	double JSON_RedPACPALL_GAIN1 ;
		JSON_RedPACPALL_GAIN1:long_name = "JSON_RedPACPALL_GAIN1" ;
		JSON_RedPACPALL_GAIN1:short_name = "GAIN1" ;
		JSON_RedPACPALL_GAIN1:var_unit = "1" ;
	double JSON_RedPACPALL_GAIN2 ;
		JSON_RedPACPALL_GAIN2:long_name = "JSON_RedPACPALL_GAIN2" ;
		JSON_RedPACPALL_GAIN2:short_name = "GAIN2" ;
		JSON_RedPACPALL_GAIN2:var_unit = "1" ;
	double JSON_RedPACPALL_GAIN3 ;
		JSON_RedPACPALL_GAIN3:long_name = "JSON_RedPACPALL_GAIN3" ;
		JSON_RedPACPALL_GAIN3:short_name = "GAIN3" ;
		JSON_RedPACPALL_GAIN3:var_unit = "1" ;
	double JSON_RedPACPALL_GAIN4 ;
		JSON_RedPACPALL_GAIN4:long_name = "JSON_RedPACPALL_GAIN4" ;
		JSON_RedPACPALL_GAIN4:short_name = "GAIN4" ;
		JSON_RedPACPALL_GAIN4:var_unit = "1" ;
	double JSON_RedPACPALL_GAIN5 ;
		JSON_RedPACPALL_GAIN5:long_name = "JSON_RedPACPALL_GAIN5" ;
		JSON_RedPACPALL_GAIN5:short_name = "GAIN5" ;
		JSON_RedPACPALL_GAIN5:var_unit = "1" ;
	double JSON_RedPACPALL_PAC_DCTAU ;
		JSON_RedPACPALL_PAC_DCTAU:long_name = "JSON_RedPACPALL_PAC_DCTAU" ;
		JSON_RedPACPALL_PAC_DCTAU:short_name = "PAC_DCTAU" ;
		JSON_RedPACPALL_PAC_DCTAU:var_unit = "ms" ;
	double JSON_RedPACPALL_PACTAU ;
		JSON_RedPACPALL_PACTAU:long_name = "JSON_RedPACPALL_PACTAU" ;
		JSON_RedPACPALL_PACTAU:short_name = "PACTAU" ;
		JSON_RedPACPALL_PACTAU:var_unit = "us" ;
	double JSON_RedPACPALL_PACATAU ;
		JSON_RedPACPALL_PACATAU:long_name = "JSON_RedPACPALL_PACATAU" ;
		JSON_RedPACPALL_PACATAU:short_name = "PACATAU" ;
		JSON_RedPACPALL_PACATAU:var_unit = "us" ;
	double JSON_RedPACPALL_QCONTROL ;
		JSON_RedPACPALL_QCONTROL:long_name = "JSON_RedPACPALL_QCONTROL" ;
		JSON_RedPACPALL_QCONTROL:short_name = "QCONTROL" ;
		JSON_RedPACPALL_QCONTROL:var_unit = "1" ;
	double JSON_RedPACPALL_QC_GAIN ;
		JSON_RedPACPALL_QC_GAIN:long_name = "JSON_RedPACPALL_QC_GAIN" ;
		JSON_RedPACPALL_QC_GAIN:short_name = "QC_GAIN" ;
		JSON_RedPACPALL_QC_GAIN:var_unit = "1" ;
	double JSON_RedPACPALL_QC_PHASE ;
		JSON_RedPACPALL_QC_PHASE:long_name = "JSON_RedPACPALL_QC_PHASE" ;
		JSON_RedPACPALL_QC_PHASE:short_name = "QC_PHASE" ;
		JSON_RedPACPALL_QC_PHASE:var_unit = "deg" ;
	double JSON_RedPACPALL_LCK_AMPLITUDE ;
		JSON_RedPACPALL_LCK_AMPLITUDE:long_name = "JSON_RedPACPALL_LCK_AMPLITUDE" ;
		JSON_RedPACPALL_LCK_AMPLITUDE:short_name = "LCK_AMPLITUDE" ;
		JSON_RedPACPALL_LCK_AMPLITUDE:var_unit = "mV1" ;
	double JSON_RedPACPALL_LCK_PHASE ;
		JSON_RedPACPALL_LCK_PHASE:long_name = "JSON_RedPACPALL_LCK_PHASE" ;
		JSON_RedPACPALL_LCK_PHASE:short_name = "LCK_PHASE" ;
		JSON_RedPACPALL_LCK_PHASE:var_unit = "deg" ;
	double JSON_RedPACPALL_FREQUENCY_MANUAL ;
		JSON_RedPACPALL_FREQUENCY_MANUAL:long_name = "JSON_RedPACPALL_FREQUENCY_MANUAL" ;
		JSON_RedPACPALL_FREQUENCY_MANUAL:short_name = "FREQUENCY_MANUAL" ;
		JSON_RedPACPALL_FREQUENCY_MANUAL:var_unit = "Hz" ;
	double JSON_RedPACPALL_FREQUENCY_CENTER ;
		JSON_RedPACPALL_FREQUENCY_CENTER:long_name = "JSON_RedPACPALL_FREQUENCY_CENTER" ;
		JSON_RedPACPALL_FREQUENCY_CENTER:short_name = "FREQUENCY_CENTER" ;
		JSON_RedPACPALL_FREQUENCY_CENTER:var_unit = "Hz" ;
	double JSON_RedPACPALL_VOLUME_MANUAL ;
		JSON_RedPACPALL_VOLUME_MANUAL:long_name = "JSON_RedPACPALL_VOLUME_MANUAL" ;
		JSON_RedPACPALL_VOLUME_MANUAL:short_name = "VOLUME_MANUAL" ;
		JSON_RedPACPALL_VOLUME_MANUAL:var_unit = "mV1" ;
	double JSON_RedPACPALL_OPERATION ;
		JSON_RedPACPALL_OPERATION:long_name = "JSON_RedPACPALL_OPERATION" ;
		JSON_RedPACPALL_OPERATION:short_name = "OPERATION" ;
		JSON_RedPACPALL_OPERATION:var_unit = "1" ;
	double JSON_RedPACPALL_PACVERBOSE ;
		JSON_RedPACPALL_PACVERBOSE:long_name = "JSON_RedPACPALL_PACVERBOSE" ;
		JSON_RedPACPALL_PACVERBOSE:short_name = "PACVERBOSE" ;
		JSON_RedPACPALL_PACVERBOSE:var_unit = "1" ;
	double JSON_RedPACPALL_TRANSPORT_DECIMATION ;
		JSON_RedPACPALL_TRANSPORT_DECIMATION:long_name = "JSON_RedPACPALL_TRANSPORT_DECIMATION" ;
		JSON_RedPACPALL_TRANSPORT_DECIMATION:short_name = "TRANSPORT_DECIMATION" ;
		JSON_RedPACPALL_TRANSPORT_DECIMATION:var_unit = "1" ;
	double JSON_RedPACPALL_TRANSPORT_MODE ;
		JSON_RedPACPALL_TRANSPORT_MODE:long_name = "JSON_RedPACPALL_TRANSPORT_MODE" ;
		JSON_RedPACPALL_TRANSPORT_MODE:short_name = "TRANSPORT_MODE" ;
		JSON_RedPACPALL_TRANSPORT_MODE:var_unit = "1" ;
	double JSON_RedPACPALL_TRANSPORT_CH3 ;
		JSON_RedPACPALL_TRANSPORT_CH3:long_name = "JSON_RedPACPALL_TRANSPORT_CH3" ;
		JSON_RedPACPALL_TRANSPORT_CH3:short_name = "TRANSPORT_CH3" ;
		JSON_RedPACPALL_TRANSPORT_CH3:var_unit = "1" ;
	double JSON_RedPACPALL_TRANSPORT_CH4 ;
		JSON_RedPACPALL_TRANSPORT_CH4:long_name = "JSON_RedPACPALL_TRANSPORT_CH4" ;
		JSON_RedPACPALL_TRANSPORT_CH4:short_name = "TRANSPORT_CH4" ;
		JSON_RedPACPALL_TRANSPORT_CH4:var_unit = "1" ;
	double JSON_RedPACPALL_TRANSPORT_CH5 ;
		JSON_RedPACPALL_TRANSPORT_CH5:long_name = "JSON_RedPACPALL_TRANSPORT_CH5" ;
		JSON_RedPACPALL_TRANSPORT_CH5:short_name = "TRANSPORT_CH5" ;
		JSON_RedPACPALL_TRANSPORT_CH5:var_unit = "1" ;
	double JSON_RedPACPALL_TUNE_DFREQ ;
		JSON_RedPACPALL_TUNE_DFREQ:long_name = "JSON_RedPACPALL_TUNE_DFREQ" ;
		JSON_RedPACPALL_TUNE_DFREQ:short_name = "TUNE_DFREQ" ;
		JSON_RedPACPALL_TUNE_DFREQ:var_unit = "Hz" ;
	double JSON_RedPACPALL_TUNE_SPAN ;
		JSON_RedPACPALL_TUNE_SPAN:long_name = "JSON_RedPACPALL_TUNE_SPAN" ;
		JSON_RedPACPALL_TUNE_SPAN:short_name = "TUNE_SPAN" ;
		JSON_RedPACPALL_TUNE_SPAN:var_unit = "Hz" ;
	double JSON_RedPACPALL_CENTER_AMPLITUDE ;
		JSON_RedPACPALL_CENTER_AMPLITUDE:long_name = "JSON_RedPACPALL_CENTER_AMPLITUDE" ;
		JSON_RedPACPALL_CENTER_AMPLITUDE:short_name = "CENTER_AMPLITUDE" ;
		JSON_RedPACPALL_CENTER_AMPLITUDE:var_unit = "mV1" ;
	double JSON_RedPACPALL_CENTER_PHASE ;
		JSON_RedPACPALL_CENTER_PHASE:long_name = "JSON_RedPACPALL_CENTER_PHASE" ;
		JSON_RedPACPALL_CENTER_PHASE:short_name = "CENTER_PHASE" ;
		JSON_RedPACPALL_CENTER_PHASE:var_unit = "deg" ;
	double JSON_RedPACPALL_CENTER_FREQUENCY ;
		JSON_RedPACPALL_CENTER_FREQUENCY:long_name = "JSON_RedPACPALL_CENTER_FREQUENCY" ;
		JSON_RedPACPALL_CENTER_FREQUENCY:short_name = "CENTER_FREQUENCY" ;
		JSON_RedPACPALL_CENTER_FREQUENCY:var_unit = "Hz" ;
	double JSON_RedPACPALL_AMPLITUDE_FB_SETPOINT ;
		JSON_RedPACPALL_AMPLITUDE_FB_SETPOINT:long_name = "JSON_RedPACPALL_AMPLITUDE_FB_SETPOINT" ;
		JSON_RedPACPALL_AMPLITUDE_FB_SETPOINT:short_name = "AMPLITUDE_FB_SETPOINT" ;
		JSON_RedPACPALL_AMPLITUDE_FB_SETPOINT:var_unit = "mV1" ;
	double JSON_RedPACPALL_AMPLITUDE_FB_CP ;
		JSON_RedPACPALL_AMPLITUDE_FB_CP:long_name = "JSON_RedPACPALL_AMPLITUDE_FB_CP" ;
		JSON_RedPACPALL_AMPLITUDE_FB_CP:short_name = "AMPLITUDE_FB_CP" ;
		JSON_RedPACPALL_AMPLITUDE_FB_CP:var_unit = "1" ;
	double JSON_RedPACPALL_AMPLITUDE_FB_CI ;
		JSON_RedPACPALL_AMPLITUDE_FB_CI:long_name = "JSON_RedPACPALL_AMPLITUDE_FB_CI" ;
		JSON_RedPACPALL_AMPLITUDE_FB_CI:short_name = "AMPLITUDE_FB_CI" ;
		JSON_RedPACPALL_AMPLITUDE_FB_CI:var_unit = "1" ;
	double JSON_RedPACPALL_EXEC_FB_UPPER ;
		JSON_RedPACPALL_EXEC_FB_UPPER:long_name = "JSON_RedPACPALL_EXEC_FB_UPPER" ;
		JSON_RedPACPALL_EXEC_FB_UPPER:short_name = "EXEC_FB_UPPER" ;
		JSON_RedPACPALL_EXEC_FB_UPPER:var_unit = "mV1" ;
	double JSON_RedPACPALL_EXEC_FB_LOWER ;
		JSON_RedPACPALL_EXEC_FB_LOWER:long_name = "JSON_RedPACPALL_EXEC_FB_LOWER" ;
		JSON_RedPACPALL_EXEC_FB_LOWER:short_name = "EXEC_FB_LOWER" ;
		JSON_RedPACPALL_EXEC_FB_LOWER:var_unit = "mV1" ;
	double JSON_RedPACPALL_AMPLITUDE_CONTROLLER ;
		JSON_RedPACPALL_AMPLITUDE_CONTROLLER:long_name = "JSON_RedPACPALL_AMPLITUDE_CONTROLLER" ;
		JSON_RedPACPALL_AMPLITUDE_CONTROLLER:short_name = "AMPLITUDE_CONTROLLER" ;
		JSON_RedPACPALL_AMPLITUDE_CONTROLLER:var_unit = "bool" ;
	double JSON_RedPACPALL_PHASE_FB_SETPOINT ;
		JSON_RedPACPALL_PHASE_FB_SETPOINT:long_name = "JSON_RedPACPALL_PHASE_FB_SETPOINT" ;
		JSON_RedPACPALL_PHASE_FB_SETPOINT:short_name = "PHASE_FB_SETPOINT" ;
		JSON_RedPACPALL_PHASE_FB_SETPOINT:var_unit = "deg" ;
	double JSON_RedPACPALL_PHASE_FB_CP ;
		JSON_RedPACPALL_PHASE_FB_CP:long_name = "JSON_RedPACPALL_PHASE_FB_CP" ;
		JSON_RedPACPALL_PHASE_FB_CP:short_name = "PHASE_FB_CP" ;
		JSON_RedPACPALL_PHASE_FB_CP:var_unit = "1" ;
	double JSON_RedPACPALL_PHASE_FB_CI ;
		JSON_RedPACPALL_PHASE_FB_CI:long_name = "JSON_RedPACPALL_PHASE_FB_CI" ;
		JSON_RedPACPALL_PHASE_FB_CI:short_name = "PHASE_FB_CI" ;
		JSON_RedPACPALL_PHASE_FB_CI:var_unit = "1" ;
	double JSON_RedPACPALL_FREQ_FB_UPPER ;
		JSON_RedPACPALL_FREQ_FB_UPPER:long_name = "JSON_RedPACPALL_FREQ_FB_UPPER" ;
		JSON_RedPACPALL_FREQ_FB_UPPER:short_name = "FREQ_FB_UPPER" ;
		JSON_RedPACPALL_FREQ_FB_UPPER:var_unit = "Hz" ;
	double JSON_RedPACPALL_FREQ_FB_LOWER ;
		JSON_RedPACPALL_FREQ_FB_LOWER:long_name = "JSON_RedPACPALL_FREQ_FB_LOWER" ;
		JSON_RedPACPALL_FREQ_FB_LOWER:short_name = "FREQ_FB_LOWER" ;
		JSON_RedPACPALL_FREQ_FB_LOWER:var_unit = "Hz" ;
	double JSON_RedPACPALL_PHASE_HOLD_AM_NOISE_LIMIT ;
		JSON_RedPACPALL_PHASE_HOLD_AM_NOISE_LIMIT:long_name = "JSON_RedPACPALL_PHASE_HOLD_AM_NOISE_LIMIT" ;
		JSON_RedPACPALL_PHASE_HOLD_AM_NOISE_LIMIT:short_name = "PHASE_HOLD_AM_NOISE_LIMIT" ;
		JSON_RedPACPALL_PHASE_HOLD_AM_NOISE_LIMIT:var_unit = "mV1" ;
	double JSON_RedPACPALL_PHASE_CONTROLLER ;
		JSON_RedPACPALL_PHASE_CONTROLLER:long_name = "JSON_RedPACPALL_PHASE_CONTROLLER" ;
		JSON_RedPACPALL_PHASE_CONTROLLER:short_name = "PHASE_CONTROLLER" ;
		JSON_RedPACPALL_PHASE_CONTROLLER:var_unit = "bool" ;
	double JSON_RedPACPALL_PHASE_UNWRAPPING_ALWAYS ;
		JSON_RedPACPALL_PHASE_UNWRAPPING_ALWAYS:long_name = "JSON_RedPACPALL_PHASE_UNWRAPPING_ALWAYS" ;
		JSON_RedPACPALL_PHASE_UNWRAPPING_ALWAYS:short_name = "PHASE_UNWRAPPING_ALWAYS" ;
		JSON_RedPACPALL_PHASE_UNWRAPPING_ALWAYS:var_unit = "bool" ;
	double JSON_RedPACPALL_PAC_ROT_AB ;
		JSON_RedPACPALL_PAC_ROT_AB:long_name = "JSON_RedPACPALL_PAC_ROT_AB" ;
		JSON_RedPACPALL_PAC_ROT_AB:short_name = "PAC_ROT_AB" ;
		JSON_RedPACPALL_PAC_ROT_AB:var_unit = "1" ;
	double JSON_RedPACPALL_SET_SINGLESHOT_TRANSPORT_TRIGGER ;
		JSON_RedPACPALL_SET_SINGLESHOT_TRANSPORT_TRIGGER:long_name = "JSON_RedPACPALL_SET_SINGLESHOT_TRANSPORT_TRIGGER" ;
		JSON_RedPACPALL_SET_SINGLESHOT_TRANSPORT_TRIGGER:short_name = "SET_SINGLESHOT_TRANSPORT_TRIGGER" ;
		JSON_RedPACPALL_SET_SINGLESHOT_TRANSPORT_TRIGGER:var_unit = "bool" ;
	double JSON_RedPACPALL_DFREQ_FB_SETPOINT ;
		JSON_RedPACPALL_DFREQ_FB_SETPOINT:long_name = "JSON_RedPACPALL_DFREQ_FB_SETPOINT" ;
		JSON_RedPACPALL_DFREQ_FB_SETPOINT:short_name = "DFREQ_FB_SETPOINT" ;
		JSON_RedPACPALL_DFREQ_FB_SETPOINT:var_unit = "Hz" ;
	double JSON_RedPACPALL_DFREQ_FB_CP ;
		JSON_RedPACPALL_DFREQ_FB_CP:long_name = "JSON_RedPACPALL_DFREQ_FB_CP" ;
		JSON_RedPACPALL_DFREQ_FB_CP:short_name = "DFREQ_FB_CP" ;
		JSON_RedPACPALL_DFREQ_FB_CP:var_unit = "1" ;
	double JSON_RedPACPALL_DFREQ_FB_CI ;
		JSON_RedPACPALL_DFREQ_FB_CI:long_name = "JSON_RedPACPALL_DFREQ_FB_CI" ;
		JSON_RedPACPALL_DFREQ_FB_CI:short_name = "DFREQ_FB_CI" ;
		JSON_RedPACPALL_DFREQ_FB_CI:var_unit = "1" ;
	double JSON_RedPACPALL_DFREQ_FB_UPPER ;
		JSON_RedPACPALL_DFREQ_FB_UPPER:long_name = "JSON_RedPACPALL_DFREQ_FB_UPPER" ;
		JSON_RedPACPALL_DFREQ_FB_UPPER:short_name = "DFREQ_FB_UPPER" ;
		JSON_RedPACPALL_DFREQ_FB_UPPER:var_unit = "mV1" ;
	double JSON_RedPACPALL_DFREQ_FB_LOWER ;
		JSON_RedPACPALL_DFREQ_FB_LOWER:long_name = "JSON_RedPACPALL_DFREQ_FB_LOWER" ;
		JSON_RedPACPALL_DFREQ_FB_LOWER:short_name = "DFREQ_FB_LOWER" ;
		JSON_RedPACPALL_DFREQ_FB_LOWER:var_unit = "mV1" ;
	double JSON_RedPACPALL_DFREQ_CONTROLLER ;
		JSON_RedPACPALL_DFREQ_CONTROLLER:long_name = "JSON_RedPACPALL_DFREQ_CONTROLLER" ;
		JSON_RedPACPALL_DFREQ_CONTROLLER:short_name = "DFREQ_CONTROLLER" ;
		JSON_RedPACPALL_DFREQ_CONTROLLER:var_unit = "bool" ;
	double JSON_RedPACPALL_DFREQ_CONTROL_Z ;
		JSON_RedPACPALL_DFREQ_CONTROL_Z:long_name = "JSON_RedPACPALL_DFREQ_CONTROL_Z" ;
		JSON_RedPACPALL_DFREQ_CONTROL_Z:short_name = "DFREQ_CONTROL_Z" ;
		JSON_RedPACPALL_DFREQ_CONTROL_Z:var_unit = "bool" ;
	double JSON_RedPACPALL_DFREQ_CONTROL_U ;
		JSON_RedPACPALL_DFREQ_CONTROL_U:long_name = "JSON_RedPACPALL_DFREQ_CONTROL_U" ;
		JSON_RedPACPALL_DFREQ_CONTROL_U:short_name = "DFREQ_CONTROL_U" ;
		JSON_RedPACPALL_DFREQ_CONTROL_U:var_unit = "bool" ;
	double JSON_RedPACPALL_PULSE_FORM_BIAS0 ;
		JSON_RedPACPALL_PULSE_FORM_BIAS0:long_name = "JSON_RedPACPALL_PULSE_FORM_BIAS0" ;
		JSON_RedPACPALL_PULSE_FORM_BIAS0:short_name = "PULSE_FORM_BIAS0" ;
		JSON_RedPACPALL_PULSE_FORM_BIAS0:var_unit = "mV1" ;
	double JSON_RedPACPALL_PULSE_FORM_BIAS1 ;
		JSON_RedPACPALL_PULSE_FORM_BIAS1:long_name = "JSON_RedPACPALL_PULSE_FORM_BIAS1" ;
		JSON_RedPACPALL_PULSE_FORM_BIAS1:short_name = "PULSE_FORM_BIAS1" ;
		JSON_RedPACPALL_PULSE_FORM_BIAS1:var_unit = "mV1" ;
	double JSON_RedPACPALL_PULSE_FORM_PHASE0 ;
		JSON_RedPACPALL_PULSE_FORM_PHASE0:long_name = "JSON_RedPACPALL_PULSE_FORM_PHASE0" ;
		JSON_RedPACPALL_PULSE_FORM_PHASE0:short_name = "PULSE_FORM_PHASE0" ;
		JSON_RedPACPALL_PULSE_FORM_PHASE0:var_unit = "deg" ;
	double JSON_RedPACPALL_PULSE_FORM_PHASE1 ;
		JSON_RedPACPALL_PULSE_FORM_PHASE1:long_name = "JSON_RedPACPALL_PULSE_FORM_PHASE1" ;
		JSON_RedPACPALL_PULSE_FORM_PHASE1:short_name = "PULSE_FORM_PHASE1" ;
		JSON_RedPACPALL_PULSE_FORM_PHASE1:var_unit = "deg" ;
	double JSON_RedPACPALL_PULSE_FORM_WIDTH0 ;
		JSON_RedPACPALL_PULSE_FORM_WIDTH0:long_name = "JSON_RedPACPALL_PULSE_FORM_WIDTH0" ;
		JSON_RedPACPALL_PULSE_FORM_WIDTH0:short_name = "PULSE_FORM_WIDTH0" ;
		JSON_RedPACPALL_PULSE_FORM_WIDTH0:var_unit = "us" ;
	double JSON_RedPACPALL_PULSE_FORM_WIDTH0IF ;
		JSON_RedPACPALL_PULSE_FORM_WIDTH0IF:long_name = "JSON_RedPACPALL_PULSE_FORM_WIDTH0IF" ;
		JSON_RedPACPALL_PULSE_FORM_WIDTH0IF:short_name = "PULSE_FORM_WIDTH0IF" ;
		JSON_RedPACPALL_PULSE_FORM_WIDTH0IF:var_unit = "us" ;
	double JSON_RedPACPALL_PULSE_FORM_WIDTH1 ;
		JSON_RedPACPALL_PULSE_FORM_WIDTH1:long_name = "JSON_RedPACPALL_PULSE_FORM_WIDTH1" ;
		JSON_RedPACPALL_PULSE_FORM_WIDTH1:short_name = "PULSE_FORM_WIDTH1" ;
		JSON_RedPACPALL_PULSE_FORM_WIDTH1:var_unit = "us" ;
	double JSON_RedPACPALL_PULSE_FORM_WIDTH1IF ;
		JSON_RedPACPALL_PULSE_FORM_WIDTH1IF:long_name = "JSON_RedPACPALL_PULSE_FORM_WIDTH1IF" ;
		JSON_RedPACPALL_PULSE_FORM_WIDTH1IF:short_name = "PULSE_FORM_WIDTH1IF" ;
		JSON_RedPACPALL_PULSE_FORM_WIDTH1IF:var_unit = "us" ;
	double JSON_RedPACPALL_PULSE_FORM_HEIGHT0 ;
		JSON_RedPACPALL_PULSE_FORM_HEIGHT0:long_name = "JSON_RedPACPALL_PULSE_FORM_HEIGHT0" ;
		JSON_RedPACPALL_PULSE_FORM_HEIGHT0:short_name = "PULSE_FORM_HEIGHT0" ;
		JSON_RedPACPALL_PULSE_FORM_HEIGHT0:var_unit = "mV1" ;
	double JSON_RedPACPALL_PULSE_FORM_HEIGHT0IF ;
		JSON_RedPACPALL_PULSE_FORM_HEIGHT0IF:long_name = "JSON_RedPACPALL_PULSE_FORM_HEIGHT0IF" ;
		JSON_RedPACPALL_PULSE_FORM_HEIGHT0IF:short_name = "PULSE_FORM_HEIGHT0IF" ;
		JSON_RedPACPALL_PULSE_FORM_HEIGHT0IF:var_unit = "mV1" ;
	double JSON_RedPACPALL_PULSE_FORM_HEIGHT1 ;
		JSON_RedPACPALL_PULSE_FORM_HEIGHT1:long_name = "JSON_RedPACPALL_PULSE_FORM_HEIGHT1" ;
		JSON_RedPACPALL_PULSE_FORM_HEIGHT1:short_name = "PULSE_FORM_HEIGHT1" ;
		JSON_RedPACPALL_PULSE_FORM_HEIGHT1:var_unit = "mV1" ;
	double JSON_RedPACPALL_PULSE_FORM_HEIGHT1IF ;
		JSON_RedPACPALL_PULSE_FORM_HEIGHT1IF:long_name = "JSON_RedPACPALL_PULSE_FORM_HEIGHT1IF" ;
		JSON_RedPACPALL_PULSE_FORM_HEIGHT1IF:short_name = "PULSE_FORM_HEIGHT1IF" ;
		JSON_RedPACPALL_PULSE_FORM_HEIGHT1IF:var_unit = "mV1" ;
	double JSON_RedPACPALL_PULSE_FORM_SHAPEXW ;
		JSON_RedPACPALL_PULSE_FORM_SHAPEXW:long_name = "JSON_RedPACPALL_PULSE_FORM_SHAPEXW" ;
		JSON_RedPACPALL_PULSE_FORM_SHAPEXW:short_name = "PULSE_FORM_SHAPEXW" ;
		JSON_RedPACPALL_PULSE_FORM_SHAPEXW:var_unit = "1" ;
	double JSON_RedPACPALL_PULSE_FORM_SHAPEXWIF ;
		JSON_RedPACPALL_PULSE_FORM_SHAPEXWIF:long_name = "JSON_RedPACPALL_PULSE_FORM_SHAPEXWIF" ;
		JSON_RedPACPALL_PULSE_FORM_SHAPEXWIF:short_name = "PULSE_FORM_SHAPEXWIF" ;
		JSON_RedPACPALL_PULSE_FORM_SHAPEXWIF:var_unit = "1" ;
	double JSON_RedPACPALL_PULSE_FORM_SHAPEX ;
		JSON_RedPACPALL_PULSE_FORM_SHAPEX:long_name = "JSON_RedPACPALL_PULSE_FORM_SHAPEX" ;
		JSON_RedPACPALL_PULSE_FORM_SHAPEX:short_name = "PULSE_FORM_SHAPEX" ;
		JSON_RedPACPALL_PULSE_FORM_SHAPEX:var_unit = "1" ;
	double JSON_RedPACPALL_PULSE_FORM_SHAPEXIF ;
		JSON_RedPACPALL_PULSE_FORM_SHAPEXIF:long_name = "JSON_RedPACPALL_PULSE_FORM_SHAPEXIF" ;
		JSON_RedPACPALL_PULSE_FORM_SHAPEXIF:short_name = "PULSE_FORM_SHAPEXIF" ;
		JSON_RedPACPALL_PULSE_FORM_SHAPEXIF:var_unit = "1" ;
	double JSON_RedPACPALL_PULSE_FORM_TRIGGER_SELECT ;
		JSON_RedPACPALL_PULSE_FORM_TRIGGER_SELECT:long_name = "JSON_RedPACPALL_PULSE_FORM_TRIGGER_SELECT" ;
		JSON_RedPACPALL_PULSE_FORM_TRIGGER_SELECT:short_name = "PULSE_FORM_TRIGGER_SELECT" ;
		JSON_RedPACPALL_PULSE_FORM_TRIGGER_SELECT:var_unit = "1" ;
	double JSON_RedPACPALL_RPSPMC_DMA_PULL_INTERVAL ;
		JSON_RedPACPALL_RPSPMC_DMA_PULL_INTERVAL:long_name = "JSON_RedPACPALL_RPSPMC_DMA_PULL_INTERVAL" ;
		JSON_RedPACPALL_RPSPMC_DMA_PULL_INTERVAL:short_name = "RPSPMC_DMA_PULL_INTERVAL" ;
		JSON_RedPACPALL_RPSPMC_DMA_PULL_INTERVAL:var_unit = "ms" ;
	double JSON_RedPACPALL_SPMC_BIAS ;
		JSON_RedPACPALL_SPMC_BIAS:long_name = "JSON_RedPACPALL_SPMC_BIAS" ;
		JSON_RedPACPALL_SPMC_BIAS:short_name = "SPMC_BIAS" ;
		JSON_RedPACPALL_SPMC_BIAS:var_unit = "V" ;
	double JSON_RedPACPALL_SPMC_GVP_STREAM_MUX_0 ;
		JSON_RedPACPALL_SPMC_GVP_STREAM_MUX_0:long_name = "JSON_RedPACPALL_SPMC_GVP_STREAM_MUX_0" ;
		JSON_RedPACPALL_SPMC_GVP_STREAM_MUX_0:short_name = "SPMC_GVP_STREAM_MUX_0" ;
		JSON_RedPACPALL_SPMC_GVP_STREAM_MUX_0:var_unit = "V" ;
	double JSON_RedPACPALL_SPMC_GVP_STREAM_MUX_1 ;
		JSON_RedPACPALL_SPMC_GVP_STREAM_MUX_1:long_name = "JSON_RedPACPALL_SPMC_GVP_STREAM_MUX_1" ;
		JSON_RedPACPALL_SPMC_GVP_STREAM_MUX_1:short_name = "SPMC_GVP_STREAM_MUX_1" ;
		JSON_RedPACPALL_SPMC_GVP_STREAM_MUX_1:var_unit = "V" ;
	double JSON_RedPACPALL_SPMC_Z_POLARITY ;
		JSON_RedPACPALL_SPMC_Z_POLARITY:long_name = "JSON_RedPACPALL_SPMC_Z_POLARITY" ;
		JSON_RedPACPALL_SPMC_Z_POLARITY:short_name = "SPMC_Z_POLARITY" ;
		JSON_RedPACPALL_SPMC_Z_POLARITY:var_unit = "V" ;
	double JSON_RedPACPALL_SPMC_Z_SERVO_MODE ;
		JSON_RedPACPALL_SPMC_Z_SERVO_MODE:long_name = "JSON_RedPACPALL_SPMC_Z_SERVO_MODE" ;
		JSON_RedPACPALL_SPMC_Z_SERVO_MODE:short_name = "SPMC_Z_SERVO_MODE" ;
		JSON_RedPACPALL_SPMC_Z_SERVO_MODE:var_unit = "1" ;
	double JSON_RedPACPALL_SPMC_Z_SERVO_SETPOINT ;
		JSON_RedPACPALL_SPMC_Z_SERVO_SETPOINT:long_name = "JSON_RedPACPALL_SPMC_Z_SERVO_SETPOINT" ;
		JSON_RedPACPALL_SPMC_Z_SERVO_SETPOINT:short_name = "SPMC_Z_SERVO_SETPOINT" ;
		JSON_RedPACPALL_SPMC_Z_SERVO_SETPOINT:var_unit = "V" ;
	double JSON_RedPACPALL_SPMC_Z_SERVO_CP ;
		JSON_RedPACPALL_SPMC_Z_SERVO_CP:long_name = "JSON_RedPACPALL_SPMC_Z_SERVO_CP" ;
		JSON_RedPACPALL_SPMC_Z_SERVO_CP:short_name = "SPMC_Z_SERVO_CP" ;
		JSON_RedPACPALL_SPMC_Z_SERVO_CP:var_unit = "1" ;
	double JSON_RedPACPALL_SPMC_Z_SERVO_CI ;
		JSON_RedPACPALL_SPMC_Z_SERVO_CI:long_name = "JSON_RedPACPALL_SPMC_Z_SERVO_CI" ;
		JSON_RedPACPALL_SPMC_Z_SERVO_CI:short_name = "SPMC_Z_SERVO_CI" ;
		JSON_RedPACPALL_SPMC_Z_SERVO_CI:var_unit = "1" ;
	double JSON_RedPACPALL_SPMC_Z_SERVO_UPPER ;
		JSON_RedPACPALL_SPMC_Z_SERVO_UPPER:long_name = "JSON_RedPACPALL_SPMC_Z_SERVO_UPPER" ;
		JSON_RedPACPALL_SPMC_Z_SERVO_UPPER:short_name = "SPMC_Z_SERVO_UPPER" ;
		JSON_RedPACPALL_SPMC_Z_SERVO_UPPER:var_unit = "V" ;
	double JSON_RedPACPALL_SPMC_Z_SERVO_LOWER ;
		JSON_RedPACPALL_SPMC_Z_SERVO_LOWER:long_name = "JSON_RedPACPALL_SPMC_Z_SERVO_LOWER" ;
		JSON_RedPACPALL_SPMC_Z_SERVO_LOWER:short_name = "SPMC_Z_SERVO_LOWER" ;
		JSON_RedPACPALL_SPMC_Z_SERVO_LOWER:var_unit = "V" ;
	double JSON_RedPACPALL_SPMC_Z_SERVO_SETPOINT_CZ ;
		JSON_RedPACPALL_SPMC_Z_SERVO_SETPOINT_CZ:long_name = "JSON_RedPACPALL_SPMC_Z_SERVO_SETPOINT_CZ" ;
		JSON_RedPACPALL_SPMC_Z_SERVO_SETPOINT_CZ:short_name = "SPMC_Z_SERVO_SETPOINT_CZ" ;
		JSON_RedPACPALL_SPMC_Z_SERVO_SETPOINT_CZ:var_unit = "V" ;
	double JSON_RedPACPALL_SPMC_Z_SERVO_IN_OFFSETCOMP ;
		JSON_RedPACPALL_SPMC_Z_SERVO_IN_OFFSETCOMP:long_name = "JSON_RedPACPALL_SPMC_Z_SERVO_IN_OFFSETCOMP" ;
		JSON_RedPACPALL_SPMC_Z_SERVO_IN_OFFSETCOMP:short_name = "SPMC_Z_SERVO_IN_OFFSETCOMP" ;
		JSON_RedPACPALL_SPMC_Z_SERVO_IN_OFFSETCOMP:var_unit = "V" ;
	double JSON_RedPACPALL_SPMC_Z_SERVO_SRC_MUX ;
		JSON_RedPACPALL_SPMC_Z_SERVO_SRC_MUX:long_name = "JSON_RedPACPALL_SPMC_Z_SERVO_SRC_MUX" ;
		JSON_RedPACPALL_SPMC_Z_SERVO_SRC_MUX:short_name = "SPMC_Z_SERVO_SRC_MUX" ;
		JSON_RedPACPALL_SPMC_Z_SERVO_SRC_MUX:var_unit = "1" ;
	double JSON_RedPACPALL_SPMC_GVP_EXECUTE ;
		JSON_RedPACPALL_SPMC_GVP_EXECUTE:long_name = "JSON_RedPACPALL_SPMC_GVP_EXECUTE" ;
		JSON_RedPACPALL_SPMC_GVP_EXECUTE:short_name = "SPMC_GVP_EXECUTE" ;
		JSON_RedPACPALL_SPMC_GVP_EXECUTE:var_unit = "1" ;
	double JSON_RedPACPALL_SPMC_GVP_RESET_OPTIONS ;
		JSON_RedPACPALL_SPMC_GVP_RESET_OPTIONS:long_name = "JSON_RedPACPALL_SPMC_GVP_RESET_OPTIONS" ;
		JSON_RedPACPALL_SPMC_GVP_RESET_OPTIONS:short_name = "SPMC_GVP_RESET_OPTIONS" ;
		JSON_RedPACPALL_SPMC_GVP_RESET_OPTIONS:var_unit = "1" ;
	double JSON_RedPACPALL_SPMC_GVP_STATUS ;
		JSON_RedPACPALL_SPMC_GVP_STATUS:long_name = "JSON_RedPACPALL_SPMC_GVP_STATUS" ;
		JSON_RedPACPALL_SPMC_GVP_STATUS:short_name = "SPMC_GVP_STATUS" ;
		JSON_RedPACPALL_SPMC_GVP_STATUS:var_unit = "1" ;
	double JSON_RedPACPALL_SPMC_GVP_VECTOR_PC ;
		JSON_RedPACPALL_SPMC_GVP_VECTOR_PC:long_name = "JSON_RedPACPALL_SPMC_GVP_VECTOR_PC" ;
		JSON_RedPACPALL_SPMC_GVP_VECTOR_PC:short_name = "SPMC_GVP_VECTOR_PC" ;
		JSON_RedPACPALL_SPMC_GVP_VECTOR_PC:var_unit = "1" ;
	double JSON_RedPACPALL_SPMC_GVP_VECTOR__N ;
		JSON_RedPACPALL_SPMC_GVP_VECTOR__N:long_name = "JSON_RedPACPALL_SPMC_GVP_VECTOR__N" ;
		JSON_RedPACPALL_SPMC_GVP_VECTOR__N:short_name = "SPMC_GVP_VECTOR__N" ;
		JSON_RedPACPALL_SPMC_GVP_VECTOR__N:var_unit = "1" ;
	double JSON_RedPACPALL_SPMC_GVP_VECTOR__O ;
		JSON_RedPACPALL_SPMC_GVP_VECTOR__O:long_name = "JSON_RedPACPALL_SPMC_GVP_VECTOR__O" ;
		JSON_RedPACPALL_SPMC_GVP_VECTOR__O:short_name = "SPMC_GVP_VECTOR__O" ;
		JSON_RedPACPALL_SPMC_GVP_VECTOR__O:var_unit = "1" ;
	double JSON_RedPACPALL_SPMC_GVP_VECTORSRC ;
		JSON_RedPACPALL_SPMC_GVP_VECTORSRC:long_name = "JSON_RedPACPALL_SPMC_GVP_VECTORSRC" ;
		JSON_RedPACPALL_SPMC_GVP_VECTORSRC:short_name = "SPMC_GVP_VECTORSRC" ;
		JSON_RedPACPALL_SPMC_GVP_VECTORSRC:var_unit = "1" ;
	double JSON_RedPACPALL_SPMC_GVP_VECTORNRP ;
		JSON_RedPACPALL_SPMC_GVP_VECTORNRP:long_name = "JSON_RedPACPALL_SPMC_GVP_VECTORNRP" ;
		JSON_RedPACPALL_SPMC_GVP_VECTORNRP:short_name = "SPMC_GVP_VECTORNRP" ;
		JSON_RedPACPALL_SPMC_GVP_VECTORNRP:var_unit = "1" ;
	double JSON_RedPACPALL_SPMC_GVP_VECTORNXT ;
		JSON_RedPACPALL_SPMC_GVP_VECTORNXT:long_name = "JSON_RedPACPALL_SPMC_GVP_VECTORNXT" ;
		JSON_RedPACPALL_SPMC_GVP_VECTORNXT:short_name = "SPMC_GVP_VECTORNXT" ;
		JSON_RedPACPALL_SPMC_GVP_VECTORNXT:var_unit = "1" ;
	double JSON_RedPACPALL_SPMC_GVP_VECTOR_DX ;
		JSON_RedPACPALL_SPMC_GVP_VECTOR_DX:long_name = "JSON_RedPACPALL_SPMC_GVP_VECTOR_DX" ;
		JSON_RedPACPALL_SPMC_GVP_VECTOR_DX:short_name = "SPMC_GVP_VECTOR_DX" ;
		JSON_RedPACPALL_SPMC_GVP_VECTOR_DX:var_unit = "V" ;
	double JSON_RedPACPALL_SPMC_GVP_VECTOR_DY ;
		JSON_RedPACPALL_SPMC_GVP_VECTOR_DY:long_name = "JSON_RedPACPALL_SPMC_GVP_VECTOR_DY" ;
		JSON_RedPACPALL_SPMC_GVP_VECTOR_DY:short_name = "SPMC_GVP_VECTOR_DY" ;
		JSON_RedPACPALL_SPMC_GVP_VECTOR_DY:var_unit = "V" ;
	double JSON_RedPACPALL_SPMC_GVP_VECTOR_DZ ;
		JSON_RedPACPALL_SPMC_GVP_VECTOR_DZ:long_name = "JSON_RedPACPALL_SPMC_GVP_VECTOR_DZ" ;
		JSON_RedPACPALL_SPMC_GVP_VECTOR_DZ:short_name = "SPMC_GVP_VECTOR_DZ" ;
		JSON_RedPACPALL_SPMC_GVP_VECTOR_DZ:var_unit = "V" ;
	double JSON_RedPACPALL_SPMC_GVP_VECTOR_DU ;
		JSON_RedPACPALL_SPMC_GVP_VECTOR_DU:long_name = "JSON_RedPACPALL_SPMC_GVP_VECTOR_DU" ;
		JSON_RedPACPALL_SPMC_GVP_VECTOR_DU:short_name = "SPMC_GVP_VECTOR_DU" ;
		JSON_RedPACPALL_SPMC_GVP_VECTOR_DU:var_unit = "V" ;
	double JSON_RedPACPALL_SPMC_GVP_VECTOR_AA ;
		JSON_RedPACPALL_SPMC_GVP_VECTOR_AA:long_name = "JSON_RedPACPALL_SPMC_GVP_VECTOR_AA" ;
		JSON_RedPACPALL_SPMC_GVP_VECTOR_AA:short_name = "SPMC_GVP_VECTOR_AA" ;
		JSON_RedPACPALL_SPMC_GVP_VECTOR_AA:var_unit = "V" ;
	double JSON_RedPACPALL_SPMC_GVP_VECTOR_BB ;
		JSON_RedPACPALL_SPMC_GVP_VECTOR_BB:long_name = "JSON_RedPACPALL_SPMC_GVP_VECTOR_BB" ;
		JSON_RedPACPALL_SPMC_GVP_VECTOR_BB:short_name = "SPMC_GVP_VECTOR_BB" ;
		JSON_RedPACPALL_SPMC_GVP_VECTOR_BB:var_unit = "V" ;
	double JSON_RedPACPALL_SPMC_GVP_VECTOR_AM ;
		JSON_RedPACPALL_SPMC_GVP_VECTOR_AM:long_name = "JSON_RedPACPALL_SPMC_GVP_VECTOR_AM" ;
		JSON_RedPACPALL_SPMC_GVP_VECTOR_AM:short_name = "SPMC_GVP_VECTOR_AM" ;
		JSON_RedPACPALL_SPMC_GVP_VECTOR_AM:var_unit = "V" ;
	double JSON_RedPACPALL_SPMC_GVP_VECTOR_FM ;
		JSON_RedPACPALL_SPMC_GVP_VECTOR_FM:long_name = "JSON_RedPACPALL_SPMC_GVP_VECTOR_FM" ;
		JSON_RedPACPALL_SPMC_GVP_VECTOR_FM:short_name = "SPMC_GVP_VECTOR_FM" ;
		JSON_RedPACPALL_SPMC_GVP_VECTOR_FM:var_unit = "V" ;
	double JSON_RedPACPALL_SPMC_GVP_VECTORSLW ;
		JSON_RedPACPALL_SPMC_GVP_VECTORSLW:long_name = "JSON_RedPACPALL_SPMC_GVP_VECTORSLW" ;
		JSON_RedPACPALL_SPMC_GVP_VECTORSLW:short_name = "SPMC_GVP_VECTORSLW" ;
		JSON_RedPACPALL_SPMC_GVP_VECTORSLW:var_unit = "ptsps" ;
	double JSON_RedPACPALL_SPMC_GVP_XVECTOR_OPCD ;
		JSON_RedPACPALL_SPMC_GVP_XVECTOR_OPCD:long_name = "JSON_RedPACPALL_SPMC_GVP_XVECTOR_OPCD" ;
		JSON_RedPACPALL_SPMC_GVP_XVECTOR_OPCD:short_name = "SPMC_GVP_XVECTOR_OPCD" ;
		JSON_RedPACPALL_SPMC_GVP_XVECTOR_OPCD:var_unit = "1" ;
	double JSON_RedPACPALL_SPMC_GVP_XVECTOR_RCHI ;
		JSON_RedPACPALL_SPMC_GVP_XVECTOR_RCHI:long_name = "JSON_RedPACPALL_SPMC_GVP_XVECTOR_RCHI" ;
		JSON_RedPACPALL_SPMC_GVP_XVECTOR_RCHI:short_name = "SPMC_GVP_XVECTOR_RCHI" ;
		JSON_RedPACPALL_SPMC_GVP_XVECTOR_RCHI:var_unit = "1" ;
	double JSON_RedPACPALL_SPMC_GVP_XVECTOR_JMPR ;
		JSON_RedPACPALL_SPMC_GVP_XVECTOR_JMPR:long_name = "JSON_RedPACPALL_SPMC_GVP_XVECTOR_JMPR" ;
		JSON_RedPACPALL_SPMC_GVP_XVECTOR_JMPR:short_name = "SPMC_GVP_XVECTOR_JMPR" ;
		JSON_RedPACPALL_SPMC_GVP_XVECTOR_JMPR:var_unit = "1" ;
	double JSON_RedPACPALL_SPMC_GVP_XVECTOR_CMPV ;
		JSON_RedPACPALL_SPMC_GVP_XVECTOR_CMPV:long_name = "JSON_RedPACPALL_SPMC_GVP_XVECTOR_CMPV" ;
		JSON_RedPACPALL_SPMC_GVP_XVECTOR_CMPV:short_name = "SPMC_GVP_XVECTOR_CMPV" ;
		JSON_RedPACPALL_SPMC_GVP_XVECTOR_CMPV:var_unit = "V" ;
	double JSON_RedPACPALL_SPMC_ALPHA ;
		JSON_RedPACPALL_SPMC_ALPHA:long_name = "JSON_RedPACPALL_SPMC_ALPHA" ;
		JSON_RedPACPALL_SPMC_ALPHA:short_name = "SPMC_ALPHA" ;
		JSON_RedPACPALL_SPMC_ALPHA:var_unit = "deg" ;
	double JSON_RedPACPALL_SPMC_SLOPE_DZX ;
		JSON_RedPACPALL_SPMC_SLOPE_DZX:long_name = "JSON_RedPACPALL_SPMC_SLOPE_DZX" ;
		JSON_RedPACPALL_SPMC_SLOPE_DZX:short_name = "SPMC_SLOPE_DZX" ;
		JSON_RedPACPALL_SPMC_SLOPE_DZX:var_unit = "1" ;
	double JSON_RedPACPALL_SPMC_SLOPE_DZY ;
		JSON_RedPACPALL_SPMC_SLOPE_DZY:long_name = "JSON_RedPACPALL_SPMC_SLOPE_DZY" ;
		JSON_RedPACPALL_SPMC_SLOPE_DZY:short_name = "SPMC_SLOPE_DZY" ;
		JSON_RedPACPALL_SPMC_SLOPE_DZY:var_unit = "1" ;
	double JSON_RedPACPALL_SPMC_SLOPE_SLEW ;
		JSON_RedPACPALL_SPMC_SLOPE_SLEW:long_name = "JSON_RedPACPALL_SPMC_SLOPE_SLEW" ;
		JSON_RedPACPALL_SPMC_SLOPE_SLEW:short_name = "SPMC_SLOPE_SLEW" ;
		JSON_RedPACPALL_SPMC_SLOPE_SLEW:var_unit = "1" ;
	double JSON_RedPACPALL_SPMC_SET_SCANPOS_X ;
		JSON_RedPACPALL_SPMC_SET_SCANPOS_X:long_name = "JSON_RedPACPALL_SPMC_SET_SCANPOS_X" ;
		JSON_RedPACPALL_SPMC_SET_SCANPOS_X:short_name = "SPMC_SET_SCANPOS_X" ;
		JSON_RedPACPALL_SPMC_SET_SCANPOS_X:var_unit = "1" ;
	double JSON_RedPACPALL_SPMC_SET_SCANPOS_Y ;
		JSON_RedPACPALL_SPMC_SET_SCANPOS_Y:long_name = "JSON_RedPACPALL_SPMC_SET_SCANPOS_Y" ;
		JSON_RedPACPALL_SPMC_SET_SCANPOS_Y:short_name = "SPMC_SET_SCANPOS_Y" ;
		JSON_RedPACPALL_SPMC_SET_SCANPOS_Y:var_unit = "1" ;
	double JSON_RedPACPALL_SPMC_SET_SCANPOS_SLEW ;
		JSON_RedPACPALL_SPMC_SET_SCANPOS_SLEW:long_name = "JSON_RedPACPALL_SPMC_SET_SCANPOS_SLEW" ;
		JSON_RedPACPALL_SPMC_SET_SCANPOS_SLEW:short_name = "SPMC_SET_SCANPOS_SLEW" ;
		JSON_RedPACPALL_SPMC_SET_SCANPOS_SLEW:var_unit = "1" ;
	double JSON_RedPACPALL_SPMC_SET_SCANPOS_OPTS ;
		JSON_RedPACPALL_SPMC_SET_SCANPOS_OPTS:long_name = "JSON_RedPACPALL_SPMC_SET_SCANPOS_OPTS" ;
		JSON_RedPACPALL_SPMC_SET_SCANPOS_OPTS:short_name = "SPMC_SET_SCANPOS_OPTS" ;
		JSON_RedPACPALL_SPMC_SET_SCANPOS_OPTS:var_unit = "1" ;
	double JSON_RedPACPALL_SPMC_SET_OFFSET_X ;
		JSON_RedPACPALL_SPMC_SET_OFFSET_X:long_name = "JSON_RedPACPALL_SPMC_SET_OFFSET_X" ;
		JSON_RedPACPALL_SPMC_SET_OFFSET_X:short_name = "SPMC_SET_OFFSET_X" ;
		JSON_RedPACPALL_SPMC_SET_OFFSET_X:var_unit = "V" ;
	double JSON_RedPACPALL_SPMC_SET_OFFSET_Y ;
		JSON_RedPACPALL_SPMC_SET_OFFSET_Y:long_name = "JSON_RedPACPALL_SPMC_SET_OFFSET_Y" ;
		JSON_RedPACPALL_SPMC_SET_OFFSET_Y:short_name = "SPMC_SET_OFFSET_Y" ;
		JSON_RedPACPALL_SPMC_SET_OFFSET_Y:var_unit = "V" ;
	double JSON_RedPACPALL_SPMC_SET_OFFSET_Z ;
		JSON_RedPACPALL_SPMC_SET_OFFSET_Z:long_name = "JSON_RedPACPALL_SPMC_SET_OFFSET_Z" ;
		JSON_RedPACPALL_SPMC_SET_OFFSET_Z:short_name = "SPMC_SET_OFFSET_Z" ;
		JSON_RedPACPALL_SPMC_SET_OFFSET_Z:var_unit = "V" ;
	double JSON_RedPACPALL_SPMC_SET_OFFSET_XY_SLEW ;
		JSON_RedPACPALL_SPMC_SET_OFFSET_XY_SLEW:long_name = "JSON_RedPACPALL_SPMC_SET_OFFSET_XY_SLEW" ;
		JSON_RedPACPALL_SPMC_SET_OFFSET_XY_SLEW:short_name = "SPMC_SET_OFFSET_XY_SLEW" ;
		JSON_RedPACPALL_SPMC_SET_OFFSET_XY_SLEW:var_unit = "Vps" ;
	double JSON_RedPACPALL_SPMC_SET_OFFSET_Z_SLEW ;
		JSON_RedPACPALL_SPMC_SET_OFFSET_Z_SLEW:long_name = "JSON_RedPACPALL_SPMC_SET_OFFSET_Z_SLEW" ;
		JSON_RedPACPALL_SPMC_SET_OFFSET_Z_SLEW:short_name = "SPMC_SET_OFFSET_Z_SLEW" ;
		JSON_RedPACPALL_SPMC_SET_OFFSET_Z_SLEW:var_unit = "1" ;
	double JSON_RedPACPALL_SPMC_BIAS_MONITOR ;
		JSON_RedPACPALL_SPMC_BIAS_MONITOR:long_name = "JSON_RedPACPALL_SPMC_BIAS_MONITOR" ;
		JSON_RedPACPALL_SPMC_BIAS_MONITOR:short_name = "SPMC_BIAS_MONITOR" ;
		JSON_RedPACPALL_SPMC_BIAS_MONITOR:var_unit = "V" ;
	double JSON_RedPACPALL_SPMC_SIGNAL_MONITOR ;
		JSON_RedPACPALL_SPMC_SIGNAL_MONITOR:long_name = "JSON_RedPACPALL_SPMC_SIGNAL_MONITOR" ;
		JSON_RedPACPALL_SPMC_SIGNAL_MONITOR:short_name = "SPMC_SIGNAL_MONITOR" ;
		JSON_RedPACPALL_SPMC_SIGNAL_MONITOR:var_unit = "V" ;
	double JSON_RedPACPALL_SPMC_AD463X_CH1_MONITOR ;
		JSON_RedPACPALL_SPMC_AD463X_CH1_MONITOR:long_name = "JSON_RedPACPALL_SPMC_AD463X_CH1_MONITOR" ;
		JSON_RedPACPALL_SPMC_AD463X_CH1_MONITOR:short_name = "SPMC_AD463X_CH1_MONITOR" ;
		JSON_RedPACPALL_SPMC_AD463X_CH1_MONITOR:var_unit = "V" ;
	double JSON_RedPACPALL_SPMC_AD463X_CH2_MONITOR ;
		JSON_RedPACPALL_SPMC_AD463X_CH2_MONITOR:long_name = "JSON_RedPACPALL_SPMC_AD463X_CH2_MONITOR" ;
		JSON_RedPACPALL_SPMC_AD463X_CH2_MONITOR:short_name = "SPMC_AD463X_CH2_MONITOR" ;
		JSON_RedPACPALL_SPMC_AD463X_CH2_MONITOR:var_unit = "V" ;
	double JSON_RedPACPALL_SPMC_X_MONITOR ;
		JSON_RedPACPALL_SPMC_X_MONITOR:long_name = "JSON_RedPACPALL_SPMC_X_MONITOR" ;
		JSON_RedPACPALL_SPMC_X_MONITOR:short_name = "SPMC_X_MONITOR" ;
		JSON_RedPACPALL_SPMC_X_MONITOR:var_unit = "V" ;
	double JSON_RedPACPALL_SPMC_Y_MONITOR ;
		JSON_RedPACPALL_SPMC_Y_MONITOR:long_name = "JSON_RedPACPALL_SPMC_Y_MONITOR" ;
		JSON_RedPACPALL_SPMC_Y_MONITOR:short_name = "SPMC_Y_MONITOR" ;
		JSON_RedPACPALL_SPMC_Y_MONITOR:var_unit = "V" ;
	double JSON_RedPACPALL_SPMC_Z_MONITOR ;
		JSON_RedPACPALL_SPMC_Z_MONITOR:long_name = "JSON_RedPACPALL_SPMC_Z_MONITOR" ;
		JSON_RedPACPALL_SPMC_Z_MONITOR:short_name = "SPMC_Z_MONITOR" ;
		JSON_RedPACPALL_SPMC_Z_MONITOR:var_unit = "V" ;
	double JSON_RedPACPALL_SPMC_X0_MONITOR ;
		JSON_RedPACPALL_SPMC_X0_MONITOR:long_name = "JSON_RedPACPALL_SPMC_X0_MONITOR" ;
		JSON_RedPACPALL_SPMC_X0_MONITOR:short_name = "SPMC_X0_MONITOR" ;
		JSON_RedPACPALL_SPMC_X0_MONITOR:var_unit = "V" ;
	double JSON_RedPACPALL_SPMC_Y0_MONITOR ;
		JSON_RedPACPALL_SPMC_Y0_MONITOR:long_name = "JSON_RedPACPALL_SPMC_Y0_MONITOR" ;
		JSON_RedPACPALL_SPMC_Y0_MONITOR:short_name = "SPMC_Y0_MONITOR" ;
		JSON_RedPACPALL_SPMC_Y0_MONITOR:var_unit = "V" ;
	double JSON_RedPACPALL_SPMC_Z0_MONITOR ;
		JSON_RedPACPALL_SPMC_Z0_MONITOR:long_name = "JSON_RedPACPALL_SPMC_Z0_MONITOR" ;
		JSON_RedPACPALL_SPMC_Z0_MONITOR:short_name = "SPMC_Z0_MONITOR" ;
		JSON_RedPACPALL_SPMC_Z0_MONITOR:var_unit = "V" ;
	double JSON_RedPACPALL_SPMC_XS_MONITOR ;
		JSON_RedPACPALL_SPMC_XS_MONITOR:long_name = "JSON_RedPACPALL_SPMC_XS_MONITOR" ;
		JSON_RedPACPALL_SPMC_XS_MONITOR:short_name = "SPMC_XS_MONITOR" ;
		JSON_RedPACPALL_SPMC_XS_MONITOR:var_unit = "V" ;
	double JSON_RedPACPALL_SPMC_YS_MONITOR ;
		JSON_RedPACPALL_SPMC_YS_MONITOR:long_name = "JSON_RedPACPALL_SPMC_YS_MONITOR" ;
		JSON_RedPACPALL_SPMC_YS_MONITOR:short_name = "SPMC_YS_MONITOR" ;
		JSON_RedPACPALL_SPMC_YS_MONITOR:var_unit = "V" ;
	double JSON_RedPACPALL_SPMC_ZS_MONITOR ;
		JSON_RedPACPALL_SPMC_ZS_MONITOR:long_name = "JSON_RedPACPALL_SPMC_ZS_MONITOR" ;
		JSON_RedPACPALL_SPMC_ZS_MONITOR:short_name = "SPMC_ZS_MONITOR" ;
		JSON_RedPACPALL_SPMC_ZS_MONITOR:var_unit = "V" ;
	double JSON_RedPACPALL_SPMC_GVP_DATA_POSITION ;
		JSON_RedPACPALL_SPMC_GVP_DATA_POSITION:long_name = "JSON_RedPACPALL_SPMC_GVP_DATA_POSITION" ;
		JSON_RedPACPALL_SPMC_GVP_DATA_POSITION:short_name = "SPMC_GVP_DATA_POSITION" ;
		JSON_RedPACPALL_SPMC_GVP_DATA_POSITION:var_unit = "1" ;
	double JSON_RedPACPALL_SPMC_BIAS_REG_MONITOR ;
		JSON_RedPACPALL_SPMC_BIAS_REG_MONITOR:long_name = "JSON_RedPACPALL_SPMC_BIAS_REG_MONITOR" ;
		JSON_RedPACPALL_SPMC_BIAS_REG_MONITOR:short_name = "SPMC_BIAS_REG_MONITOR" ;
		JSON_RedPACPALL_SPMC_BIAS_REG_MONITOR:var_unit = "V" ;
	double JSON_RedPACPALL_SPMC_BIAS_SET_MONITOR ;
		JSON_RedPACPALL_SPMC_BIAS_SET_MONITOR:long_name = "JSON_RedPACPALL_SPMC_BIAS_SET_MONITOR" ;
		JSON_RedPACPALL_SPMC_BIAS_SET_MONITOR:short_name = "SPMC_BIAS_SET_MONITOR" ;
		JSON_RedPACPALL_SPMC_BIAS_SET_MONITOR:var_unit = "V" ;
	double JSON_RedPACPALL_SPMC_GVPU_MONITOR ;
		JSON_RedPACPALL_SPMC_GVPU_MONITOR:long_name = "JSON_RedPACPALL_SPMC_GVPU_MONITOR" ;
		JSON_RedPACPALL_SPMC_GVPU_MONITOR:short_name = "SPMC_GVPU_MONITOR" ;
		JSON_RedPACPALL_SPMC_GVPU_MONITOR:var_unit = "V" ;
	double JSON_RedPACPALL_SPMC_GVPA_MONITOR ;
		JSON_RedPACPALL_SPMC_GVPA_MONITOR:long_name = "JSON_RedPACPALL_SPMC_GVPA_MONITOR" ;
		JSON_RedPACPALL_SPMC_GVPA_MONITOR:short_name = "SPMC_GVPA_MONITOR" ;
		JSON_RedPACPALL_SPMC_GVPA_MONITOR:var_unit = "V" ;
	double JSON_RedPACPALL_SPMC_GVPB_MONITOR ;
		JSON_RedPACPALL_SPMC_GVPB_MONITOR:long_name = "JSON_RedPACPALL_SPMC_GVPB_MONITOR" ;
		JSON_RedPACPALL_SPMC_GVPB_MONITOR:short_name = "SPMC_GVPB_MONITOR" ;
		JSON_RedPACPALL_SPMC_GVPB_MONITOR:var_unit = "V" ;
	double JSON_RedPACPALL_SPMC_GVPAMC_MONITOR ;
		JSON_RedPACPALL_SPMC_GVPAMC_MONITOR:long_name = "JSON_RedPACPALL_SPMC_GVPAMC_MONITOR" ;
		JSON_RedPACPALL_SPMC_GVPAMC_MONITOR:short_name = "SPMC_GVPAMC_MONITOR" ;
		JSON_RedPACPALL_SPMC_GVPAMC_MONITOR:var_unit = "V" ;
	double JSON_RedPACPALL_SPMC_GVPFMC_MONITOR ;
		JSON_RedPACPALL_SPMC_GVPFMC_MONITOR:long_name = "JSON_RedPACPALL_SPMC_GVPFMC_MONITOR" ;
		JSON_RedPACPALL_SPMC_GVPFMC_MONITOR:short_name = "SPMC_GVPFMC_MONITOR" ;
		JSON_RedPACPALL_SPMC_GVPFMC_MONITOR:var_unit = "V" ;
	double JSON_RedPACPALL_SPMC_MUX_MONITOR ;
		JSON_RedPACPALL_SPMC_MUX_MONITOR:long_name = "JSON_RedPACPALL_SPMC_MUX_MONITOR" ;
		JSON_RedPACPALL_SPMC_MUX_MONITOR:short_name = "SPMC_MUX_MONITOR" ;
		JSON_RedPACPALL_SPMC_MUX_MONITOR:var_unit = "1" ;
	double JSON_RedPACPALL_SPMC_UPTIME_SECONDS ;
		JSON_RedPACPALL_SPMC_UPTIME_SECONDS:long_name = "JSON_RedPACPALL_SPMC_UPTIME_SECONDS" ;
		JSON_RedPACPALL_SPMC_UPTIME_SECONDS:short_name = "SPMC_UPTIME_SECONDS" ;
		JSON_RedPACPALL_SPMC_UPTIME_SECONDS:var_unit = "s" ;
	double JSON_RedPACPALL_SPMC_LCK_MODE ;
		JSON_RedPACPALL_SPMC_LCK_MODE:long_name = "JSON_RedPACPALL_SPMC_LCK_MODE" ;
		JSON_RedPACPALL_SPMC_LCK_MODE:short_name = "SPMC_LCK_MODE" ;
		JSON_RedPACPALL_SPMC_LCK_MODE:var_unit = "1" ;
	double JSON_RedPACPALL_SPMC_LCK_FREQUENCY ;
		JSON_RedPACPALL_SPMC_LCK_FREQUENCY:long_name = "JSON_RedPACPALL_SPMC_LCK_FREQUENCY" ;
		JSON_RedPACPALL_SPMC_LCK_FREQUENCY:short_name = "SPMC_LCK_FREQUENCY" ;
		JSON_RedPACPALL_SPMC_LCK_FREQUENCY:var_unit = "Hz" ;
	double JSON_RedPACPALL_SPMC_LCK_VOLUME ;
		JSON_RedPACPALL_SPMC_LCK_VOLUME:long_name = "JSON_RedPACPALL_SPMC_LCK_VOLUME" ;
		JSON_RedPACPALL_SPMC_LCK_VOLUME:short_name = "SPMC_LCK_VOLUME" ;
		JSON_RedPACPALL_SPMC_LCK_VOLUME:var_unit = "V" ;
	double JSON_RedPACPALL_SPMC_LCK_TARGET ;
		JSON_RedPACPALL_SPMC_LCK_TARGET:long_name = "JSON_RedPACPALL_SPMC_LCK_TARGET" ;
		JSON_RedPACPALL_SPMC_LCK_TARGET:short_name = "SPMC_LCK_TARGET" ;
		JSON_RedPACPALL_SPMC_LCK_TARGET:var_unit = "1" ;
	double JSON_RedPACPALL_SPMC_LCK_GAIN ;
		JSON_RedPACPALL_SPMC_LCK_GAIN:long_name = "JSON_RedPACPALL_SPMC_LCK_GAIN" ;
		JSON_RedPACPALL_SPMC_LCK_GAIN:short_name = "SPMC_LCK_GAIN" ;
		JSON_RedPACPALL_SPMC_LCK_GAIN:var_unit = "1" ;
	double JSON_RedPACPALL_SPMC_LCK1_BQ2_MAG_MONITOR ;
		JSON_RedPACPALL_SPMC_LCK1_BQ2_MAG_MONITOR:long_name = "JSON_RedPACPALL_SPMC_LCK1_BQ2_MAG_MONITOR" ;
		JSON_RedPACPALL_SPMC_LCK1_BQ2_MAG_MONITOR:short_name = "SPMC_LCK1_BQ2_MAG_MONITOR" ;
		JSON_RedPACPALL_SPMC_LCK1_BQ2_MAG_MONITOR:var_unit = "V" ;
	double JSON_RedPACPALL_SPMC_LCK1_BQ2_PH_MONITOR ;
		JSON_RedPACPALL_SPMC_LCK1_BQ2_PH_MONITOR:long_name = "JSON_RedPACPALL_SPMC_LCK1_BQ2_PH_MONITOR" ;
		JSON_RedPACPALL_SPMC_LCK1_BQ2_PH_MONITOR:short_name = "SPMC_LCK1_BQ2_PH_MONITOR" ;
		JSON_RedPACPALL_SPMC_LCK1_BQ2_PH_MONITOR:var_unit = "deg" ;
	double JSON_RedPACPALL_SPMC_RF_GEN_MODE ;
		JSON_RedPACPALL_SPMC_RF_GEN_MODE:long_name = "JSON_RedPACPALL_SPMC_RF_GEN_MODE" ;
		JSON_RedPACPALL_SPMC_RF_GEN_MODE:short_name = "SPMC_RF_GEN_MODE" ;
		JSON_RedPACPALL_SPMC_RF_GEN_MODE:var_unit = "1" ;
	double JSON_RedPACPALL_SPMC_RF_GEN_FREQUENCY ;
		JSON_RedPACPALL_SPMC_RF_GEN_FREQUENCY:long_name = "JSON_RedPACPALL_SPMC_RF_GEN_FREQUENCY" ;
		JSON_RedPACPALL_SPMC_RF_GEN_FREQUENCY:short_name = "SPMC_RF_GEN_FREQUENCY" ;
		JSON_RedPACPALL_SPMC_RF_GEN_FREQUENCY:var_unit = "Hz" ;
	double JSON_RedPACPALL_SPMC_RF_GEN_FMSCALE ;
		JSON_RedPACPALL_SPMC_RF_GEN_FMSCALE:long_name = "JSON_RedPACPALL_SPMC_RF_GEN_FMSCALE" ;
		JSON_RedPACPALL_SPMC_RF_GEN_FMSCALE:short_name = "SPMC_RF_GEN_FMSCALE" ;
		JSON_RedPACPALL_SPMC_RF_GEN_FMSCALE:var_unit = "1" ;
	double JSON_RedPACPALL_SPMC_RF_GEN_OUT_MUX ;
		JSON_RedPACPALL_SPMC_RF_GEN_OUT_MUX:long_name = "JSON_RedPACPALL_SPMC_RF_GEN_OUT_MUX" ;
		JSON_RedPACPALL_SPMC_RF_GEN_OUT_MUX:short_name = "SPMC_RF_GEN_OUT_MUX" ;
		JSON_RedPACPALL_SPMC_RF_GEN_OUT_MUX:var_unit = "1" ;
	double JSON_RedPACPALL_SPMC_SC_FILTER_MODE ;
		JSON_RedPACPALL_SPMC_SC_FILTER_MODE:long_name = "JSON_RedPACPALL_SPMC_SC_FILTER_MODE" ;
		JSON_RedPACPALL_SPMC_SC_FILTER_MODE:short_name = "SPMC_SC_FILTER_MODE" ;
		JSON_RedPACPALL_SPMC_SC_FILTER_MODE:var_unit = "1" ;
	double JSON_RedPACPALL_SPMC_SC_FILTER_SELECT ;
		JSON_RedPACPALL_SPMC_SC_FILTER_SELECT:long_name = "JSON_RedPACPALL_SPMC_SC_FILTER_SELECT" ;
		JSON_RedPACPALL_SPMC_SC_FILTER_SELECT:short_name = "SPMC_SC_FILTER_SELECT" ;
		JSON_RedPACPALL_SPMC_SC_FILTER_SELECT:var_unit = "1" ;
	double JSON_RedPACPALL_SPMC_SC_BQ_COEF_B0 ;
		JSON_RedPACPALL_SPMC_SC_BQ_COEF_B0:long_name = "JSON_RedPACPALL_SPMC_SC_BQ_COEF_B0" ;
		JSON_RedPACPALL_SPMC_SC_BQ_COEF_B0:short_name = "SPMC_SC_BQ_COEF_B0" ;
		JSON_RedPACPALL_SPMC_SC_BQ_COEF_B0:var_unit = "1" ;
	double JSON_RedPACPALL_SPMC_SC_BQ_COEF_B1 ;
		JSON_RedPACPALL_SPMC_SC_BQ_COEF_B1:long_name = "JSON_RedPACPALL_SPMC_SC_BQ_COEF_B1" ;
		JSON_RedPACPALL_SPMC_SC_BQ_COEF_B1:short_name = "SPMC_SC_BQ_COEF_B1" ;
		JSON_RedPACPALL_SPMC_SC_BQ_COEF_B1:var_unit = "1" ;
	double JSON_RedPACPALL_SPMC_SC_BQ_COEF_B2 ;
		JSON_RedPACPALL_SPMC_SC_BQ_COEF_B2:long_name = "JSON_RedPACPALL_SPMC_SC_BQ_COEF_B2" ;
		JSON_RedPACPALL_SPMC_SC_BQ_COEF_B2:short_name = "SPMC_SC_BQ_COEF_B2" ;
		JSON_RedPACPALL_SPMC_SC_BQ_COEF_B2:var_unit = "1" ;
	double JSON_RedPACPALL_SPMC_SC_BQ_COEF_A0 ;
		JSON_RedPACPALL_SPMC_SC_BQ_COEF_A0:long_name = "JSON_RedPACPALL_SPMC_SC_BQ_COEF_A0" ;
		JSON_RedPACPALL_SPMC_SC_BQ_COEF_A0:short_name = "SPMC_SC_BQ_COEF_A0" ;
		JSON_RedPACPALL_SPMC_SC_BQ_COEF_A0:var_unit = "1" ;
	double JSON_RedPACPALL_SPMC_SC_BQ_COEF_A1 ;
		JSON_RedPACPALL_SPMC_SC_BQ_COEF_A1:long_name = "JSON_RedPACPALL_SPMC_SC_BQ_COEF_A1" ;
		JSON_RedPACPALL_SPMC_SC_BQ_COEF_A1:short_name = "SPMC_SC_BQ_COEF_A1" ;
		JSON_RedPACPALL_SPMC_SC_BQ_COEF_A1:var_unit = "1" ;
	double JSON_RedPACPALL_SPMC_SC_BQ_COEF_A2 ;
		JSON_RedPACPALL_SPMC_SC_BQ_COEF_A2:long_name = "JSON_RedPACPALL_SPMC_SC_BQ_COEF_A2" ;
		JSON_RedPACPALL_SPMC_SC_BQ_COEF_A2:short_name = "SPMC_SC_BQ_COEF_A2" ;
		JSON_RedPACPALL_SPMC_SC_BQ_COEF_A2:var_unit = "1" ;
	double JSON_RedPACPALL_SPMC_LCK_ACLKS_MONITOR ;
		JSON_RedPACPALL_SPMC_LCK_ACLKS_MONITOR:long_name = "JSON_RedPACPALL_SPMC_LCK_ACLKS_MONITOR" ;
		JSON_RedPACPALL_SPMC_LCK_ACLKS_MONITOR:short_name = "SPMC_LCK_ACLKS_MONITOR" ;
		JSON_RedPACPALL_SPMC_LCK_ACLKS_MONITOR:var_unit = "1" ;
	double JSON_RedPACPALL_SPMC_LCK_ILEN_MONITOR ;
		JSON_RedPACPALL_SPMC_LCK_ILEN_MONITOR:long_name = "JSON_RedPACPALL_SPMC_LCK_ILEN_MONITOR" ;
		JSON_RedPACPALL_SPMC_LCK_ILEN_MONITOR:short_name = "SPMC_LCK_ILEN_MONITOR" ;
		JSON_RedPACPALL_SPMC_LCK_ILEN_MONITOR:var_unit = "1" ;
	double JSON_RedPACPALL_SPMC_LCK_DECII_MONITOR ;
		JSON_RedPACPALL_SPMC_LCK_DECII_MONITOR:long_name = "JSON_RedPACPALL_SPMC_LCK_DECII_MONITOR" ;
		JSON_RedPACPALL_SPMC_LCK_DECII_MONITOR:short_name = "SPMC_LCK_DECII_MONITOR" ;
		JSON_RedPACPALL_SPMC_LCK_DECII_MONITOR:var_unit = "1" ;
	double JSON_RedPACPALL_RPSPMC_SERVER_VERSION ;
		JSON_RedPACPALL_RPSPMC_SERVER_VERSION:long_name = "JSON_RedPACPALL_RPSPMC_SERVER_VERSION" ;
		JSON_RedPACPALL_RPSPMC_SERVER_VERSION:short_name = "RPSPMC_SERVER_VERSION" ;
		JSON_RedPACPALL_RPSPMC_SERVER_VERSION:var_unit = "hex" ;
	double JSON_RedPACPALL_RPSPMC_SERVER_DATE ;
		JSON_RedPACPALL_RPSPMC_SERVER_DATE:long_name = "JSON_RedPACPALL_RPSPMC_SERVER_DATE" ;
		JSON_RedPACPALL_RPSPMC_SERVER_DATE:short_name = "RPSPMC_SERVER_DATE" ;
		JSON_RedPACPALL_RPSPMC_SERVER_DATE:var_unit = "hex" ;
	double JSON_RedPACPALL_RPSPMC_FPGAIMPL_VERSION ;
		JSON_RedPACPALL_RPSPMC_FPGAIMPL_VERSION:long_name = "JSON_RedPACPALL_RPSPMC_FPGAIMPL_VERSION" ;
		JSON_RedPACPALL_RPSPMC_FPGAIMPL_VERSION:short_name = "RPSPMC_FPGAIMPL_VERSION" ;
		JSON_RedPACPALL_RPSPMC_FPGAIMPL_VERSION:var_unit = "hex" ;
	double JSON_RedPACPALL_RPSPMC_FPGAIMPL_DATE ;
		JSON_RedPACPALL_RPSPMC_FPGAIMPL_DATE:long_name = "JSON_RedPACPALL_RPSPMC_FPGAIMPL_DATE" ;
		JSON_RedPACPALL_RPSPMC_FPGAIMPL_DATE:short_name = "RPSPMC_FPGAIMPL_DATE" ;
		JSON_RedPACPALL_RPSPMC_FPGAIMPL_DATE:var_unit = "hex" ;
	double JSON_RedPACPALL_RPSPMC_FPGA_STARTUP ;
		JSON_RedPACPALL_RPSPMC_FPGA_STARTUP:long_name = "JSON_RedPACPALL_RPSPMC_FPGA_STARTUP" ;
		JSON_RedPACPALL_RPSPMC_FPGA_STARTUP:short_name = "RPSPMC_FPGA_STARTUP" ;
		JSON_RedPACPALL_RPSPMC_FPGA_STARTUP:var_unit = "1" ;
	double JSON_RedPACPALL_RPSPMC_FPGA_STARTUPCNT ;
		JSON_RedPACPALL_RPSPMC_FPGA_STARTUPCNT:long_name = "JSON_RedPACPALL_RPSPMC_FPGA_STARTUPCNT" ;
		JSON_RedPACPALL_RPSPMC_FPGA_STARTUPCNT:short_name = "RPSPMC_FPGA_STARTUPCNT" ;
		JSON_RedPACPALL_RPSPMC_FPGA_STARTUPCNT:var_unit = "1" ;
	double JSON_RedPACPALL_RPSPMC_INITITAL_TRANSFER_ACK ;
		JSON_RedPACPALL_RPSPMC_INITITAL_TRANSFER_ACK:long_name = "JSON_RedPACPALL_RPSPMC_INITITAL_TRANSFER_ACK" ;
		JSON_RedPACPALL_RPSPMC_INITITAL_TRANSFER_ACK:short_name = "RPSPMC_INITITAL_TRANSFER_ACK" ;
		JSON_RedPACPALL_RPSPMC_INITITAL_TRANSFER_ACK:var_unit = "1" ;
	double JSON_RedPACPALL_SPMC_AD5791_GLC_CH ;
		JSON_RedPACPALL_SPMC_AD5791_GLC_CH:long_name = "JSON_RedPACPALL_SPMC_AD5791_GLC_CH" ;
		JSON_RedPACPALL_SPMC_AD5791_GLC_CH:short_name = "SPMC_AD5791_GLC_CH" ;
		JSON_RedPACPALL_SPMC_AD5791_GLC_CH:var_unit = "1" ;
	double JSON_RedPACPALL_SPMC_AD5791_GLC_BIT ;
		JSON_RedPACPALL_SPMC_AD5791_GLC_BIT:long_name = "JSON_RedPACPALL_SPMC_AD5791_GLC_BIT" ;
		JSON_RedPACPALL_SPMC_AD5791_GLC_BIT:short_name = "SPMC_AD5791_GLC_BIT" ;
		JSON_RedPACPALL_SPMC_AD5791_GLC_BIT:var_unit = "1" ;
	double JSON_RedPACPALL_SPMC_AD5791_GLC_VALPOS ;
		JSON_RedPACPALL_SPMC_AD5791_GLC_VALPOS:long_name = "JSON_RedPACPALL_SPMC_AD5791_GLC_VALPOS" ;
		JSON_RedPACPALL_SPMC_AD5791_GLC_VALPOS:short_name = "SPMC_AD5791_GLC_VALPOS" ;
		JSON_RedPACPALL_SPMC_AD5791_GLC_VALPOS:var_unit = "1" ;
	double JSON_RedPACPALL_SPMC_AD5791_GLC_VALNEG ;
		JSON_RedPACPALL_SPMC_AD5791_GLC_VALNEG:long_name = "JSON_RedPACPALL_SPMC_AD5791_GLC_VALNEG" ;
		JSON_RedPACPALL_SPMC_AD5791_GLC_VALNEG:short_name = "SPMC_AD5791_GLC_VALNEG" ;
		JSON_RedPACPALL_SPMC_AD5791_GLC_VALNEG:var_unit = "1" ;
	double JSON_RedPACPALL_SPMC_GVP_RAW_VECTOR_WRITE ;
		JSON_RedPACPALL_SPMC_GVP_RAW_VECTOR_WRITE:long_name = "JSON_RedPACPALL_SPMC_GVP_RAW_VECTOR_WRITE" ;
		JSON_RedPACPALL_SPMC_GVP_RAW_VECTOR_WRITE:short_name = "SPMC_GVP_RAW_VECTOR_WRITE" ;
		JSON_RedPACPALL_SPMC_GVP_RAW_VECTOR_WRITE:var_unit = "1" ;
	double JSON_RedPACPALL_SPMC_GVP_VECTOR_RAW_NII ;
		JSON_RedPACPALL_SPMC_GVP_VECTOR_RAW_NII:long_name = "JSON_RedPACPALL_SPMC_GVP_VECTOR_RAW_NII" ;
		JSON_RedPACPALL_SPMC_GVP_VECTOR_RAW_NII:short_name = "SPMC_GVP_VECTOR_RAW_NII" ;
		JSON_RedPACPALL_SPMC_GVP_VECTOR_RAW_NII:var_unit = "1" ;
	double JSON_RedPACPALL_SPMC_GVP_VECTOR_RAW_DECII ;
		JSON_RedPACPALL_SPMC_GVP_VECTOR_RAW_DECII:long_name = "JSON_RedPACPALL_SPMC_GVP_VECTOR_RAW_DECII" ;
		JSON_RedPACPALL_SPMC_GVP_VECTOR_RAW_DECII:short_name = "SPMC_GVP_VECTOR_RAW_DECII" ;
		JSON_RedPACPALL_SPMC_GVP_VECTOR_RAW_DECII:var_unit = "1" ;
	double JSON_RedPACPALL__PHASE_FB_CP ;
		JSON_RedPACPALL__PHASE_FB_CP:long_name = "JSON_RedPACPALL__PHASE_FB_CP" ;
		JSON_RedPACPALL__PHASE_FB_CP:short_name = "_PHASE_FB_CP" ;
		JSON_RedPACPALL__PHASE_FB_CP:var_unit = "dB" ;
	double JSON_RedPACPALL__PHASE_FB_CI ;
		JSON_RedPACPALL__PHASE_FB_CI:long_name = "JSON_RedPACPALL__PHASE_FB_CI" ;
		JSON_RedPACPALL__PHASE_FB_CI:short_name = "_PHASE_FB_CI" ;
		JSON_RedPACPALL__PHASE_FB_CI:var_unit = "dB" ;
	double JSON_RedPACPALL__AMPLITUDE_FB_CP ;
		JSON_RedPACPALL__AMPLITUDE_FB_CP:long_name = "JSON_RedPACPALL__AMPLITUDE_FB_CP" ;
		JSON_RedPACPALL__AMPLITUDE_FB_CP:short_name = "_AMPLITUDE_FB_CP" ;
		JSON_RedPACPALL__AMPLITUDE_FB_CP:var_unit = "dB" ;
	double JSON_RedPACPALL__AMPLITUDE_FB_CI ;
		JSON_RedPACPALL__AMPLITUDE_FB_CI:long_name = "JSON_RedPACPALL__AMPLITUDE_FB_CI" ;
		JSON_RedPACPALL__AMPLITUDE_FB_CI:short_name = "_AMPLITUDE_FB_CI" ;
		JSON_RedPACPALL__AMPLITUDE_FB_CI:var_unit = "dB" ;
	double JSON_RedPACPALL__PHASE_FB_CP_dB ;
		JSON_RedPACPALL__PHASE_FB_CP_dB:long_name = "JSON_RedPACPALL__PHASE_FB_CP_dB" ;
		JSON_RedPACPALL__PHASE_FB_CP_dB:short_name = "_PHASE_FB_CP_dB" ;
		JSON_RedPACPALL__PHASE_FB_CP_dB:var_unit = "dB" ;
	double JSON_RedPACPALL__PHASE_FB_CI_dB ;
		JSON_RedPACPALL__PHASE_FB_CI_dB:long_name = "JSON_RedPACPALL__PHASE_FB_CI_dB" ;
		JSON_RedPACPALL__PHASE_FB_CI_dB:short_name = "_PHASE_FB_CI_dB" ;
		JSON_RedPACPALL__PHASE_FB_CI_dB:var_unit = "dB" ;
	double JSON_RedPACPALL__AMPLITUDE_FB_CP_dB ;
		JSON_RedPACPALL__AMPLITUDE_FB_CP_dB:long_name = "JSON_RedPACPALL__AMPLITUDE_FB_CP_dB" ;
		JSON_RedPACPALL__AMPLITUDE_FB_CP_dB:short_name = "_AMPLITUDE_FB_CP_dB" ;
		JSON_RedPACPALL__AMPLITUDE_FB_CP_dB:var_unit = "dB" ;
	double JSON_RedPACPALL__AMPLITUDE_FB_CI_dB ;
		JSON_RedPACPALL__AMPLITUDE_FB_CI_dB:long_name = "JSON_RedPACPALL__AMPLITUDE_FB_CI_dB" ;
		JSON_RedPACPALL__AMPLITUDE_FB_CI_dB:short_name = "_AMPLITUDE_FB_CI_dB" ;
		JSON_RedPACPALL__AMPLITUDE_FB_CI_dB:var_unit = "dB" ;

// global attributes:
		:Creator = "gxsm4" ;
		:Version = "4.3.0" ;
		:build_from = "pzahl@ Thu Nov 20 08:08:07 PM EST 2025" ;
		:DataIOVer = "Gxsm4-NetCDF4-V4.3.0ff" ;
		:HardwareCtrlType = "RPSPMC:SPM" ;
		:HardwareConnectionDev = "RPSPMC on 192.168.0.6 connected." ;
		:InstrumentType = "STM" ;
		:InstrumentName = "Quantum" ;
data:

 FloatField =
  0.5514958, 0.5514981, 0.5514992, 0.5514982, 0.5514983, 0.5514987, 
    0.5514984, 0.551462,
  0.5514995, 0.5514987, 0.5514987, 0.5514987, 0.5514979, 0.5514984, 
    0.5514972, 0.5514982,
  0.5514984, 0.551498, 0.5514726, 0.5514672, 0.5514631, 0.5514699, 0.5514981, 
    0.5514992,
  0.5514948, 0.5514984, 0.5514991, 0.5514995, 0.5514992, 0.5514994, 
    0.5514992, 0.5514997,
  0.5514994, 0.5514994, 0.5514987, 0.5514997, 0.5514987, 0.5514983, 
    0.5514989, 0.5514987,
  0.5515003, 0.5514993, 0.5514992, 0.5514993, 0.5514737, 0.5514574, 
    0.5514966, 0.5515001,
  0.5514979, 0.5514992, 0.5514964, 0.5514984, 0.5514992, 0.5514986, 
    0.5514991, 0.5514988,
  0.5515006, 0.5515006, 0.5514993, 0.5514989, 0.5515001, 0.5515002, 0.551499, 
    0.5514994 ;

 time = 2 ;

 value = 0 ;

 dimx = -200, -142.8571, -85.71429, -28.57143, 28.57143, 85.71429, 142.8571, 
    200 ;

 dimy = 200, 142.8571, 85.71429, 28.57143, -28.57143, -85.71429, -142.8571, 
    -200 ;

 reftime = "Sat Nov 22 22:45:09 2025\n",
    "" ;

 comment = "pzahl@phenom\n",
    "Session Date: Sat Nov 22 22:35:28 2025\n",
    "" ;

 title = "title not set" ;

 type = "not set" ;

 username = "pzahl" ;

 dateofscan = "Sat Nov 22 22:45:08 2025 " ;

 rangex = 400 ;

 rangey = 400 ;

 rangez = 1000 ;

 dx = 57.1428571428571 ;

 dy = 57.1428571428571 ;

 dz = 1 ;

 opt_xpiezo_av = 100 ;

 opt_ypiezo_av = 100 ;

 opt_zpiezo_av = 1000 ;

 offsetx = 2000 ;

 offsety = -1000 ;

 alpha = 0 ;

 contrast = 90791479.6050706 ;

 bright = 4387.67442719179 ;

 vrange_z = 9.02177168565776e-05 ;

 voffset_z = 0 ;

 t_start = 1763869509 ;

 t_end = 1763869511 ;

 viewmode = 2 ;

 basename = "/home/pzahl/SVN/Gxsm4NC4/Gxsm4/bd/NC4Tst025-Xp-Current.nc" ;

 LInfo_dsc =
  "Bias",
  "Layer",
  "Name: X+ Current",
  "Sat Nov 22 22:45:08 2025 ",
  "Current",
  "Layer-Param",
  "Frame-Start: Sat Nov 22 22:45:09 2025\n",
    "",
  "X-size original",
  "Y-size original",
  "SetPoint",
  "ZSetPoint" ;

 LInfo_fmt =
  "%s: %5.3f mV",
  "%s: %03.0f",
  "",
  "",
  "%s: %5.2f nA",
  "%s: %5.3f [V]",
  "",
  "%s: Rx: %5.1f \303\205",
  "%s: Ry: %5.1f \303\205",
  "%s: %5.2f V",
  "%s: %5.2f  \303\205" ;

 LInfo_fmo =
  "%5.3f mV",
  "%03.0f",
  "",
  "",
  "%5.2f nA",
  "%5.3f [V]",
  "",
  "Rx: %5.1f \303\205",
  "Ry: %5.1f \303\205",
  "%5.2f V",
  "%5.2f  \303\205" ;

 LInfo_values =
  0, 0,
  0, 0,
  0, 0,
  0, 0,
  1, 0,
  0, 0,
  0, 0,
  400, 0,
  400, 0,
  0, 0,
  0, 0 ;

 spm_scancontrol = "TopDown " ;

 extra_scan_info = "Extra Scan Info: N/A" ;

 JSON_RedPACPALL_DC_OFFSET = -13.830476 ;

 JSON_RedPACPALL_CPU_LOAD = 15 ;

 JSON_RedPACPALL_COUNTER = 314.2 ;

 JSON_RedPACPALL_FREE_RAM = 148525056 ;

 JSON_RedPACPALL_EXEC_MONITOR = 399.963379 ;

 JSON_RedPACPALL_DDS_FREQ_MONITOR = 32765.530001 ;

 JSON_RedPACPALL_VOLUME_MONITOR = 0.032138 ;

 JSON_RedPACPALL_PHASE_MONITOR = 11.246508 ;

 JSON_RedPACPALL_DFREQ_MONITOR = 0 ;

 JSON_RedPACPALL_CONTROL_DFREQ_MONITOR = 1.921713 ;

 JSON_RedPACPALL_PARAMETER_PERIOD = 100 ;

 JSON_RedPACPALL_SIGNAL_PERIOD = 200 ;

 JSON_RedPACPALL_BRAM_WRITE_ADR = 9980 ;

 JSON_RedPACPALL_BRAM_SAMPLE_POS = 4990 ;

 JSON_RedPACPALL_BRAM_FINISHED = 0 ;

 JSON_RedPACPALL_SHR_DEC_DATA = 18 ;

 JSON_RedPACPALL_GAIN1 = 1 ;

 JSON_RedPACPALL_GAIN2 = 1 ;

 JSON_RedPACPALL_GAIN3 = 1 ;

 JSON_RedPACPALL_GAIN4 = 1 ;

 JSON_RedPACPALL_GAIN5 = 1 ;

 JSON_RedPACPALL_PAC_DCTAU = 1000 ;

 JSON_RedPACPALL_PACTAU = 88 ;

 JSON_RedPACPALL_PACATAU = 66 ;

 JSON_RedPACPALL_QCONTROL = 0 ;

 JSON_RedPACPALL_QC_GAIN = 0 ;

 JSON_RedPACPALL_QC_PHASE = 0 ;

 JSON_RedPACPALL_LCK_AMPLITUDE = 0 ;

 JSON_RedPACPALL_LCK_PHASE = 0 ;

 JSON_RedPACPALL_FREQUENCY_MANUAL = 32765.53 ;

 JSON_RedPACPALL_FREQUENCY_CENTER = 32765.53 ;

 JSON_RedPACPALL_VOLUME_MANUAL = 400 ;

 JSON_RedPACPALL_OPERATION = 5 ;

 JSON_RedPACPALL_PACVERBOSE = 0 ;

 JSON_RedPACPALL_TRANSPORT_DECIMATION = 262144 ;

 JSON_RedPACPALL_TRANSPORT_MODE = 5 ;

 JSON_RedPACPALL_TRANSPORT_CH3 = 0 ;

 JSON_RedPACPALL_TRANSPORT_CH4 = 1 ;

 JSON_RedPACPALL_TRANSPORT_CH5 = 1 ;

 JSON_RedPACPALL_TUNE_DFREQ = 0.025 ;

 JSON_RedPACPALL_TUNE_SPAN = 20 ;

 JSON_RedPACPALL_CENTER_AMPLITUDE = 0 ;

 JSON_RedPACPALL_CENTER_PHASE = 0 ;

 JSON_RedPACPALL_CENTER_FREQUENCY = 0 ;

 JSON_RedPACPALL_AMPLITUDE_FB_SETPOINT = 10 ;

 JSON_RedPACPALL_AMPLITUDE_FB_CP = 0.000178 ;

 JSON_RedPACPALL_AMPLITUDE_FB_CI = 1 ;

 JSON_RedPACPALL_EXEC_FB_UPPER = 200 ;

 JSON_RedPACPALL_EXEC_FB_LOWER = -20 ;

 JSON_RedPACPALL_AMPLITUDE_CONTROLLER = 0 ;

 JSON_RedPACPALL_PHASE_FB_SETPOINT = 28 ;

 JSON_RedPACPALL_PHASE_FB_CP = 1e-05 ;

 JSON_RedPACPALL_PHASE_FB_CI = 0 ;

 JSON_RedPACPALL_FREQ_FB_UPPER = 33000 ;

 JSON_RedPACPALL_FREQ_FB_LOWER = 30000 ;

 JSON_RedPACPALL_PHASE_HOLD_AM_NOISE_LIMIT = 1 ;

 JSON_RedPACPALL_PHASE_CONTROLLER = 0 ;

 JSON_RedPACPALL_PHASE_UNWRAPPING_ALWAYS = 0 ;

 JSON_RedPACPALL_PAC_ROT_AB = 0 ;

 JSON_RedPACPALL_SET_SINGLESHOT_TRANSPORT_TRIGGER = 0 ;

 JSON_RedPACPALL_DFREQ_FB_SETPOINT = 0.167 ;

 JSON_RedPACPALL_DFREQ_FB_CP = 0.000158 ;

 JSON_RedPACPALL_DFREQ_FB_CI = 0 ;

 JSON_RedPACPALL_DFREQ_FB_UPPER = 9000 ;

 JSON_RedPACPALL_DFREQ_FB_LOWER = -9000 ;

 JSON_RedPACPALL_DFREQ_CONTROLLER = 0 ;

 JSON_RedPACPALL_DFREQ_CONTROL_Z = 0 ;

 JSON_RedPACPALL_DFREQ_CONTROL_U = 0 ;

 JSON_RedPACPALL_PULSE_FORM_BIAS0 = 0 ;

 JSON_RedPACPALL_PULSE_FORM_BIAS1 = 0 ;

 JSON_RedPACPALL_PULSE_FORM_PHASE0 = 0 ;

 JSON_RedPACPALL_PULSE_FORM_PHASE1 = 0 ;

 JSON_RedPACPALL_PULSE_FORM_WIDTH0 = 0 ;

 JSON_RedPACPALL_PULSE_FORM_WIDTH0IF = 0 ;

 JSON_RedPACPALL_PULSE_FORM_WIDTH1 = 0 ;

 JSON_RedPACPALL_PULSE_FORM_WIDTH1IF = 0 ;

 JSON_RedPACPALL_PULSE_FORM_HEIGHT0 = 0 ;

 JSON_RedPACPALL_PULSE_FORM_HEIGHT0IF = 0 ;

 JSON_RedPACPALL_PULSE_FORM_HEIGHT1 = 0 ;

 JSON_RedPACPALL_PULSE_FORM_HEIGHT1IF = 0 ;

 JSON_RedPACPALL_PULSE_FORM_SHAPEXW = 0 ;

 JSON_RedPACPALL_PULSE_FORM_SHAPEXWIF = 0 ;

 JSON_RedPACPALL_PULSE_FORM_SHAPEX = 0 ;

 JSON_RedPACPALL_PULSE_FORM_SHAPEXIF = 0 ;

 JSON_RedPACPALL_PULSE_FORM_TRIGGER_SELECT = 0 ;

 JSON_RedPACPALL_RPSPMC_DMA_PULL_INTERVAL = 10 ;

 JSON_RedPACPALL_SPMC_BIAS = 0 ;

 JSON_RedPACPALL_SPMC_GVP_STREAM_MUX_0 = 50462976 ;

 JSON_RedPACPALL_SPMC_GVP_STREAM_MUX_1 = 1284 ;

 JSON_RedPACPALL_SPMC_Z_POLARITY = 1 ;

 JSON_RedPACPALL_SPMC_Z_SERVO_MODE = 0 ;

 JSON_RedPACPALL_SPMC_Z_SERVO_SETPOINT = 1 ;

 JSON_RedPACPALL_SPMC_Z_SERVO_CP = 0 ;

 JSON_RedPACPALL_SPMC_Z_SERVO_CI = 0.000245 ;

 JSON_RedPACPALL_SPMC_Z_SERVO_UPPER = 0 ;

 JSON_RedPACPALL_SPMC_Z_SERVO_LOWER = -5 ;

 JSON_RedPACPALL_SPMC_Z_SERVO_SETPOINT_CZ = 0 ;

 JSON_RedPACPALL_SPMC_Z_SERVO_IN_OFFSETCOMP = 0 ;

 JSON_RedPACPALL_SPMC_Z_SERVO_SRC_MUX = 1 ;

 JSON_RedPACPALL_SPMC_GVP_EXECUTE = 0 ;

 JSON_RedPACPALL_SPMC_GVP_RESET_OPTIONS = 0 ;

 JSON_RedPACPALL_SPMC_GVP_STATUS = 1392 ;

 JSON_RedPACPALL_SPMC_GVP_VECTOR_PC = 4 ;

 JSON_RedPACPALL_SPMC_GVP_VECTOR__N = 0 ;

 JSON_RedPACPALL_SPMC_GVP_VECTOR__O = 0 ;

 JSON_RedPACPALL_SPMC_GVP_VECTORSRC = 49152 ;

 JSON_RedPACPALL_SPMC_GVP_VECTORNRP = 0 ;

 JSON_RedPACPALL_SPMC_GVP_VECTORNXT = 0 ;

 JSON_RedPACPALL_SPMC_GVP_VECTOR_DX = 0 ;

 JSON_RedPACPALL_SPMC_GVP_VECTOR_DY = 0 ;

 JSON_RedPACPALL_SPMC_GVP_VECTOR_DZ = 0 ;

 JSON_RedPACPALL_SPMC_GVP_VECTOR_DU = 0 ;

 JSON_RedPACPALL_SPMC_GVP_VECTOR_AA = 0 ;

 JSON_RedPACPALL_SPMC_GVP_VECTOR_BB = 0 ;

 JSON_RedPACPALL_SPMC_GVP_VECTOR_AM = 0 ;

 JSON_RedPACPALL_SPMC_GVP_VECTOR_FM = 0 ;

 JSON_RedPACPALL_SPMC_GVP_VECTORSLW = 0 ;

 JSON_RedPACPALL_SPMC_GVP_XVECTOR_OPCD = 0 ;

 JSON_RedPACPALL_SPMC_GVP_XVECTOR_RCHI = 0 ;

 JSON_RedPACPALL_SPMC_GVP_XVECTOR_JMPR = 0 ;

 JSON_RedPACPALL_SPMC_GVP_XVECTOR_CMPV = 0 ;

 JSON_RedPACPALL_SPMC_ALPHA = 0 ;

 JSON_RedPACPALL_SPMC_SLOPE_DZX = 0 ;

 JSON_RedPACPALL_SPMC_SLOPE_DZY = 0 ;

 JSON_RedPACPALL_SPMC_SLOPE_SLEW = 0 ;

 JSON_RedPACPALL_SPMC_SET_SCANPOS_X = 0 ;

 JSON_RedPACPALL_SPMC_SET_SCANPOS_Y = 0 ;

 JSON_RedPACPALL_SPMC_SET_SCANPOS_SLEW = 0 ;

 JSON_RedPACPALL_SPMC_SET_SCANPOS_OPTS = 0 ;

 JSON_RedPACPALL_SPMC_SET_OFFSET_X = 1.999998 ;

 JSON_RedPACPALL_SPMC_SET_OFFSET_Y = -0.999999 ;

 JSON_RedPACPALL_SPMC_SET_OFFSET_Z = 0 ;

 JSON_RedPACPALL_SPMC_SET_OFFSET_XY_SLEW = 3.653037 ;

 JSON_RedPACPALL_SPMC_SET_OFFSET_Z_SLEW = 0 ;

 JSON_RedPACPALL_SPMC_BIAS_MONITOR = 0 ;

 JSON_RedPACPALL_SPMC_SIGNAL_MONITOR = 0.551458 ;

 JSON_RedPACPALL_SPMC_AD463X_CH1_MONITOR = 0.551479 ;

 JSON_RedPACPALL_SPMC_AD463X_CH2_MONITOR = -2e-05 ;

 JSON_RedPACPALL_SPMC_X_MONITOR = 1.799994 ;

 JSON_RedPACPALL_SPMC_Y_MONITOR = -1.257143 ;

 JSON_RedPACPALL_SPMC_Z_MONITOR = -0.000916 ;

 JSON_RedPACPALL_SPMC_X0_MONITOR = 1.999998 ;

 JSON_RedPACPALL_SPMC_Y0_MONITOR = -0.999999 ;

 JSON_RedPACPALL_SPMC_Z0_MONITOR = 0 ;

 JSON_RedPACPALL_SPMC_XS_MONITOR = -0.2 ;

 JSON_RedPACPALL_SPMC_YS_MONITOR = -0.257143 ;

 JSON_RedPACPALL_SPMC_ZS_MONITOR = -0.000911 ;

 JSON_RedPACPALL_SPMC_GVP_DATA_POSITION = 0 ;

 JSON_RedPACPALL_SPMC_BIAS_REG_MONITOR = 0 ;

 JSON_RedPACPALL_SPMC_BIAS_SET_MONITOR = 0 ;

 JSON_RedPACPALL_SPMC_GVPU_MONITOR = 0 ;

 JSON_RedPACPALL_SPMC_GVPA_MONITOR = 0 ;

 JSON_RedPACPALL_SPMC_GVPB_MONITOR = 0 ;

 JSON_RedPACPALL_SPMC_GVPAMC_MONITOR = 0 ;

 JSON_RedPACPALL_SPMC_GVPFMC_MONITOR = 0 ;

 JSON_RedPACPALL_SPMC_MUX_MONITOR = 0 ;

 JSON_RedPACPALL_SPMC_UPTIME_SECONDS = 2399.612429 ;

 JSON_RedPACPALL_SPMC_LCK_MODE = 0 ;

 JSON_RedPACPALL_SPMC_LCK_FREQUENCY = 0 ;

 JSON_RedPACPALL_SPMC_LCK_VOLUME = 0 ;

 JSON_RedPACPALL_SPMC_LCK_TARGET = 0 ;

 JSON_RedPACPALL_SPMC_LCK_GAIN = 0 ;

 JSON_RedPACPALL_SPMC_LCK1_BQ2_MAG_MONITOR = 6e-06 ;

 JSON_RedPACPALL_SPMC_LCK1_BQ2_PH_MONITOR = 0.040544 ;

 JSON_RedPACPALL_SPMC_RF_GEN_MODE = 0 ;

 JSON_RedPACPALL_SPMC_RF_GEN_FREQUENCY = 0 ;

 JSON_RedPACPALL_SPMC_RF_GEN_FMSCALE = 0 ;

 JSON_RedPACPALL_SPMC_RF_GEN_OUT_MUX = 0 ;

 JSON_RedPACPALL_SPMC_SC_FILTER_MODE = 0 ;

 JSON_RedPACPALL_SPMC_SC_FILTER_SELECT = 0 ;

 JSON_RedPACPALL_SPMC_SC_BQ_COEF_B0 = 0 ;

 JSON_RedPACPALL_SPMC_SC_BQ_COEF_B1 = 0 ;

 JSON_RedPACPALL_SPMC_SC_BQ_COEF_B2 = 0 ;

 JSON_RedPACPALL_SPMC_SC_BQ_COEF_A0 = 0 ;

 JSON_RedPACPALL_SPMC_SC_BQ_COEF_A1 = 0 ;

 JSON_RedPACPALL_SPMC_SC_BQ_COEF_A2 = 0 ;

 JSON_RedPACPALL_SPMC_LCK_ACLKS_MONITOR = 1 ;

 JSON_RedPACPALL_SPMC_LCK_ILEN_MONITOR = 0 ;

 JSON_RedPACPALL_SPMC_LCK_DECII_MONITOR = 57343 ;

 JSON_RedPACPALL_RPSPMC_SERVER_VERSION = 1441826 ;

 JSON_RedPACPALL_RPSPMC_SERVER_DATE = 539300099 ;

 JSON_RedPACPALL_RPSPMC_FPGAIMPL_VERSION = -335478631 ;

 JSON_RedPACPALL_RPSPMC_FPGAIMPL_DATE = 539300100 ;

 JSON_RedPACPALL_RPSPMC_FPGA_STARTUP = 0 ;

 JSON_RedPACPALL_RPSPMC_FPGA_STARTUPCNT = 2 ;

 JSON_RedPACPALL_RPSPMC_INITITAL_TRANSFER_ACK = 99 ;

 JSON_RedPACPALL_SPMC_AD5791_GLC_CH = 0 ;

 JSON_RedPACPALL_SPMC_AD5791_GLC_BIT = 0 ;

 JSON_RedPACPALL_SPMC_AD5791_GLC_VALPOS = 0 ;

 JSON_RedPACPALL_SPMC_AD5791_GLC_VALNEG = 0 ;

 JSON_RedPACPALL_SPMC_GVP_RAW_VECTOR_WRITE = 0 ;

 JSON_RedPACPALL_SPMC_GVP_VECTOR_RAW_NII = 0 ;

 JSON_RedPACPALL_SPMC_GVP_VECTOR_RAW_DECII = 0 ;

 JSON_RedPACPALL__PHASE_FB_CP = 1e-05 ;

 JSON_RedPACPALL__PHASE_FB_CI = 3.12607936712396e-08 ;

 JSON_RedPACPALL__AMPLITUDE_FB_CP = 0.000177827941003892 ;

 JSON_RedPACPALL__AMPLITUDE_FB_CI = 1 ;

 JSON_RedPACPALL__PHASE_FB_CP_dB = -100 ;

 JSON_RedPACPALL__PHASE_FB_CI_dB = -150.1 ;

 JSON_RedPACPALL__AMPLITUDE_FB_CP_dB = -75 ;

 JSON_RedPACPALL__AMPLITUDE_FB_CI_dB = 0 ;
}

~~~



