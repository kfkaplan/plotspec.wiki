Written by Kyle Kaplan April 24, 2018

Previous versions of this code had major issues which are now fixed in the latest version.  If you have any questions or encounter issues please contact Kyle Kaplan (kfkaplan@email.arizona.edu) for help.

***
# Introduction

Using the datacube building code, IGRINS slit-scans of extended emission line objects (i.e. nebulae) can be combined into a single flux calibrated 3D datacube reminiscent of the channel maps used in radio and sub-mm astronomy.  Given the proper astrometry, these datacubes allow the exploration of spatially resolved emission line flux ratios and can be combined with data from other instruments.

***
# Install

The datacube code relies on the _plotspec.py_ python library which is designed to process 2D IGRINS emission line data.  Download the latest version of plotspec along with the datacube building demo from:
https://github.com/kfkaplan/plotspec

Plotspec and the datacube code are designed to run in python 2.7.  Anaconda (https://anaconda.org) is the recommended python environment.  Other python setups might work but people have had issues in the past with other setups.  

The code requires following python libraries:
* astropy (usually comes with anaconda)
* bottleneck (you probably need to install)
* pylab (usually comes with python)
* scipy (usually comes with python)
* numpy (usually comes with python)
* matplotlib (usually comes with python)

Make sure the proper settings and paths are set at the top of plotspec.py:

```
#Global variables user should set
pipeline_path = '/Volumes/home/plp/'
save_path = '/Volumes/home/results/'
#pipeline_path = '/Volumes/IGRINS_Data/plp/' #Paths for running on linux laptop
#save_path = '/Volumes/IGRINS_Data/results/'
#save_path = '/home/kfkaplan/Desktop/results/'
#pipeline_path = '/Volumes/IGRINS_data_Backup/plp/'
#save_path = '/Volumes/IGRINS_data_Backup/results/' #Define path for saving temporary files'
scratch_path = save_path + 'scratch/' #Define a scratch path for saving some temporary files
if not os.path.exists(scratch_path): #Check if directory exists
	print 'Directory '+ scratch_path + ' does not exist.  Making new directory.'
	os.mkdir(scratch_path) #If path does not exist, make directory
#default_wave_pivot = 0.625 #Scale where overlapping orders (in wavelength space) get stitched (0.0 is blue side, 1.0 is red side, 0.5 is in the middle)
default_wave_pivot = 0.85 #Scale where overlapping orders (in wavelength space) get stitched (0.0 is blue side, 1.0 is red side, 0.5 is in the middle)
set_velocity_range =100.0 # +/- km/s for interpolated velocity grid
set_velocity_res = 1.0 #Resolution of velocity grid
#slit_length = 62 #Number of pixels along slit in both H and K bands
slit_length = 100 #Number of pixels along slit in both H and K bands
block = 750 #Block of pixels used for median smoothing, using iteratively bigger multiples of block
cosmic_horizontal_mask = 3 #Number of pixels to median smooth horizontally (in wavelength space) when searching for cosmics
cosmic_horizontal_limit  = 10.0 #Number of times the data must be above it's own median smoothed self to find cosmic rays
cosmic_s2n_min = 2.5 #Minimum S/N needed to flag a pixel as a cosmic ray
```

A note about code performance:

There is theoretically no limit to how many IGRINS slits can be combined into one large datacube, beyond computing power and memory.  Larger cubes take longer to make and eat up large amounts of RAM.  The code is designed for functionality, and has not been been optimized for performance.  If you plan to construct large datacubes, a fast computer with plenty of RAM is highly recommended.


***
# Parts of the datacube building code

The datacube building code consists of the following files:

* **datacube_demo.py**  
  Script for creating and processing the datacube.  It loads the datacube making library into memory, builds the datacube, and saves the output fits files specified by the user.
* **make_datacube.py**  
  Python datacube making library.  Imported by _datacube_demo.py_.  User sets important variables at top of the library.
* **demo_datacube_input.dat**  
  Text input file specifying all the details for the individual IGRINS observations that make up the slit-scan that will be combined to create the datacube.
* **plotspec.py**  
  Python library imported by make_datacube.py that has the various classes and definitions used to analyze 2D  IGRINS data.

***
# Datacube geometry

The geometry of the datacube is the transformation between the xy spaxel coordinates of the datacube to angular coordinates on the sky.  Knowing the geometry is important because it show how you must set up the positions for the slit-scan observations and sets the final astrometry calculated and stored in the FITS header.

The datacube plate scale is calculated by dividing the IGRINS slit length in arcseconds by the number of vertical (y direction) pixels found in the 2D spectra outputted by the pipeline.  The IGRINS slit length depends on the telescope the instrument was on (14.8, 9.3, and 4.9 arcseconds on McDonald, DCT, or Gemini South respectively)  and is set near the top of make_datacube.py.  The code will automatically scale the slit width  to match the slit length (a ratio of 1/15):
```
length_of_slit_on_sky = 15.0 #Length of the slit on the sky, in arcseconds, depends on the telescope IGRINS was on, here it is set for McDonald
```

The reference slit is the geometric "zero point" for the datacube.   The center of the reference slit sets the 0,0 position for the x,y coordinates of the datacube which the positions of all other slits are specified relative to. The position angle (PA) of the reference slit sets the angle of the x,y grid for the datacube upon which all other slits in the scan are painted into.  The reference slit's information is set near the top of _make_datacube.py_:
```
ra = 83.83205 #RA of center of reference slit pointing in decimal degrees
dec = -5.42417 #Dec of center of reference slit pointing in decimal degrees
reference_pointing_date = 20141125  #Night of pointing where the center of the slit is used to determine the RA and Dec. for the astrometry
reference_pointing_frameno = 120  #Frame number of pointing where center of the slit is used to determine the RA and Dec for the astrometry
```
The variables _reference_pointing_date_ and _reference_pointing_frameno_ refer to the night and frame number of the reference slit.  The reference slit will be a frame listed somewhere in the input file.  The RA and Dec. are the right ascension and declination in J2000 decimal degrees of the center of the reference slit.  The rest of the vital information for the reference slit is stored in the input file _datacube_demo_input.dat_:
```
20141125	120	135.0	0.0	0.0	3.0	126	118	6.410	6.412	0.85	1.0	H2_demo.dat	8.0	-	1
```
The 1st and 2nd columns store the night and frame number of the reference slit, and should match the variables _reference_pointing_date_ and _reference_pointing_frameno_ set at the top of _make_datacube.py_.  The 3rd, 4th, and 5th columns store information about the geometry.  The 3rd column is the PA of the IGRINS slit on the sky, which is measured in degrees from the north rotated towards the east.  The top of the slit would be pointing north if the PA=0 degrees.  The default PA for the IGRINS slit is 90 degrees or east-west.  In the demo here, it is 135 degrees for the reference slit.  The 4th and 5th columns represent the shift in x and y from the center of the reference slit in units of arcseconds.  These shifts can be specified in fractions of an arcseconds, and the code will round to the nearest whole spaxel.  The demo above has the x and y shifts set to 0 since we are starting from the center of the reference slit. 

The positive y direction always points towards the top of the long axis of the reference slit, and the positive x-direction always points to the right of the short axis of the reference slit from the perspective where the slit top is oriented upwards.  The orientation of the x,y axes depends on the PA of the reference slit.  This can be a bit confusing is illustrated in the following figures below.

From the perspective that the cardinal directions on the sky are fixed, the orientation of the xy pixel coordinates depend on the PA of the reference slit as follows:

<img src="https://github.com/kfkaplan/plotspec/raw/master/wiki_images/orientation_table_cardinal_fixed.png"  width="90%" align="center">

From the perspective that the xy pixel coordinates of the datacube are fixed and the reference slit is centered at 0,0 with the slit top oriented upwards, the orientaiton of the cardinal directions on the sky depend on PA as follows:

<img src="https://github.com/kfkaplan/plotspec/raw/master/wiki_images/orientation_table_xy_fixed.png"  width="90%" align="center">

After the orientation of the reference slit is set up, the rest of the slit positions in the slit-scan are specified relative to the reference slit in the input file _datacube_demo_input.dat_:

```
20141125	120	135.0	0.0	0.0	3.0	126	118	6.410	6.412	0.85	1.0	H2_demo.dat	8.0	-	1
20161230	85	45.0	0.0	0.0	7.0	99	99	5.515	5.500	1.0	0.0	H2_demo.dat	10.0	-	1
20141125	119	135.0	-1.0	0.0	1.0	126	118	6.410	6.412	0.85	1.0	H2_demo.dat	8.0	-	1
20141125	123	135.0	-2.0	0.0	1.0	126	118	6.410	6.412	0.85	1.0	H2_demo.dat	8.0	-	1
20141125	121	135.0	1.0	0.0	1.0	126	118	6.410	6.412	0.85	1.0	H2_demo.dat	8.0	-	1
20141125	125	135.0	2.0	0.0	1.0	126	118	6.410	6.412	0.85	1.0	H2_demo.dat	8.0	-	1
20141125	133	135.0	3.0	0.0	1.0	126	118	6.410	6.412	0.85	1.0	H2_demo.dat	8.0	-	1
```

For now we will focus on the first five columns of the input file, and discuss the other columns later.  Each slit in the slit-scan has a night and frame number which are specified in the 1st and 2nd columns.  Slits can be all from the same night, or from different nights, but they must all be taken on the same telescope since the plate scale for the datacube is fixed.  The third column specifies the PA of each slit.  The PA of the reference slit can be any angle but all other slits must be right angles to the PA of the reference slit.  This is due to the fact the datacube building code paints the slits into the cube in x,y spaxel space and does not do any interpolation.  The 4th and 5th columns store the x and y spaxel offset in arcseconds from the center of the reference slit. 

In the demo example here, the IGRINS slit is 1 arcsec wide on the 2.7 m telescope at McDonald Observatory and each slit in the scan is directly next to the previous one.  The reference slit is at a PA of 135 degrees and is parallel to all the other slits, except one.  Most of the the other slits have a PA of 135 degrees, and are offset from the reference slit in the x direction by up to 3 arcseconds.  A single slit is rotated 90 degrees from the reference slit to a PA of 90 degrees and is centered at x,y = 0,0.  This perpendicular slit is for flux calibrating all the other slits in the scan to each other (the relative flux calibration process is discussed later).  The datacube building code will dynamically size the x,y pixel grid so all the slits in the scan fit on it.  The figures below show the geometry of the datacube specified in the demo: 

<img src="https://github.com/kfkaplan/plotspec/raw/master/wiki_images/slit_scan_cardinal_fixed.png"  width="40%" align="center">
<img src="https://github.com/kfkaplan/plotspec/raw/master/wiki_images/slit_scan_xy_fixed.png"  width="50%" align="center">




***
# Telluric Correction and Relative Flux Calibration With A0V Standard Stars

Getting scientific results from datacubes relies upon accurate emission line flux ratios, which require a good correction for the telluric absorption lines and good relative flux calibration across the entire wavelength range observed by IGRINS (H & K bands 1.45-2.45 µm). We have chosen to use A0V stars as standards for IGRINS because they have a well known continuum shape, broad H I absorption lines, and weak metal lines in the near-IR. The standard star for a given slit in the slit-scan should have been observed at a similar airmass and in similar atmospheric conditions as the science data.

For the telluric correction and relative flux calibration of individual IGRINS slits, we follow techniques similar to those used by Spextool (Vacca et al. 2003, http://irtfweb.ifa.hawaii.edu/~spex). These techniques are exactly the same as those followed for ordinary plotspec (non-datacube building) scripts. We start by assuming every A0V star has a continuum shape similar to that of Vega and construct a synthetic A0V spectrum by modifying the model Vega spectrum vegallpr25.50000resam5 by R. Kurucz (http://kurucz.havard.edu/stars.html). We artificially redden the model Vega spectrum to match the V and B magnitudes of the A0V standard star, and then scale and broaden the stellar H I absorption lines in the model to match the lines observed in the A0V standard star spectrum. We divide the IGRINS spectrum by this synthetic modified Vega spectrum to derive the ratio of counts-to-flux at each wavelength which simultaneously gives the relative flux calibration and corrects telluric absorption.

To ensure the modified model Vega spectrum matches the observed A0V standard star for each IGRINS slit in the slit-scan, some information needs to be updated in the input file datacube_demo_input.dat:

```
20141125	120	135.0	0.0	0.0	3.0	126	118	6.410	6.412	0.85	1.0	H2_demo.dat	8.0	-	1
20161230	85	45.0	0.0	0.0	7.0	99	99	5.515	5.500	1.0	0.0	H2_demo.dat	10.0	-	1
20141125	119	135.0	-1.0	0.0	1.0	126	118	6.410	6.412	0.85	1.0	H2_demo.dat	8.0	-	1
20141125	123	135.0	-2.0	0.0	1.0	126	118	6.410	6.412	0.85	1.0	H2_demo.dat	8.0	-	1
20141125	121	135.0	1.0	0.0	1.0	126	118	6.410	6.412	0.85	1.0	H2_demo.dat	8.0	-	1
20141125	125	135.0	2.0	0.0	1.0	126	118	6.410	6.412	0.85	1.0	H2_demo.dat	8.0	-	1
20141125	133	135.0	3.0	0.0	1.0	126	118	6.410	6.412	0.85	1.0	H2_demo.dat	8.0	-	1
```
Modify the following columns in the input file:

*  **Column 7**  
  Specifies the frame number of the A0V standard star observed in the same night as the science observation for this slit. It is fine if multiple slit positions from the same night can share the same standard star provided the airmass and atmospheric conditions are the same for all slit positions.
*  **Column 9**  
Specifies the V magnitude of the A0V standard star to account for any reddening in its spectrum. The V magnitude can easily be looked up in SIMBAD (http://simbad.u-strasbg.fr/simbad/).
*  **Column 10**  
Same as column 9 but specifies the B magnitude.
*  **Column 11**  
Scale of the H I absorption lines in the A0V standard star vs. the model Vega spectrum. Larger numbers mean deeper H I lines. Smaller numbers mean shallower H I lines. The default value = 1.0 which is equal to the scale of the Vega H I lines.
*  **Column 12**  
Gaussian smoothing of the H I absorption lines in the model Vega spectrum to fit the broadening of the H I lines in the A0V standard star spectrum. Larger numbers mean more smoothing and broader H I lines. Smaller numbers mean less smoothing and narrower H I lines. The default value = 0.0 which matches the (narrow) H I lines found in the model Vega spectrum.

To see how well the H I lines in the modified Vega spectrum fits the A0V standard star spectrum, set the variable _save_checks_ at the top of _make_datacube.py_ to _True_:
```
save_checks = True #Save pdfs of the output of each pointing (used for checking flux calibration, ect.)
```
For every slit in the slit-scan listed in the input file, setting _save_checks = True_ will create a file called _check_flux_calib_NIGHT_FRAME.pdf_ inside a directory named after the datacube (set at the top of _make_datacube.py_ under _ which itself is situated inside the _save_path_ directory which is set at the top of _plotspec.py_:

Each  _check_flux_calib_NIGHT_FRAME.pdf_  displays the following on the first page.

<img src="https://github.com/kfkaplan/plotspec/raw/master/wiki_images/check_flux_calib_page1.jpg"  width="100%" align="center">

This is a zoom in of four Brackett H I absorption lines in the A0V standard star spectrum.  The grey colored plot-line is the non-blaze corrected IGIRNS spectrum of the A0V star.  Here the blaze curves for the individual IGRINS orders are quite evident.  The narrow absorption features (much more narrow than the H I lines) are the telluric absorption lines.  The black plot-line is the same spectrum as the grey line but with the H I lines from the modified Vega spectrum divided out.  The blue plot-lines are the "estimated" continuum flux for the A0V star determined by fitting and averaging the what the pipeline thinks is the continuum and blaze function found in adjacent orders.  The goal here is to properly adjust the depth and broadening of the H I lines (columns 11 and 12 in the input file) to best fit the H I lines in the Vega model to the actual A0V standard star spectrum.  The better the fit, the closer the black plot-line matches as close as possible to the blue plot-line.

The second page of _check_flux_calib_NIGHT_FRAME.pdf_ looks like this:

<img src="https://github.com/kfkaplan/plotspec/raw/master/wiki_images/check_flux_calib_page2.jpg"  width="100%" align="center">

This page shows the unmodified model Vega spectrum as the dashed blue plot-line, and the model continuum artificially reddened to match the A0V standard star as the solid black plot-line.  There is nothing that really needs adjusting in the input file for this, since the A0V standard's B and V magnitudes (columns 9 and 10 in the input file) are easily obtained from SIMBAD.

You will want to iterate a few times, modifying columns 11 and 12 in the input file and checking each slit pointing's _check_flux_calib_NIGHT_FRAME.pdf_ file to best fit the Vega model's H I absorption lines to the actual A0V standard star's spectrum to get the best telluric correction and relative flux calibration.  For multiple slits observed in the same night, you usually only need to do this for one A0V star which can be shared among multiple slits, but you will need separate standards for slits observed on different nights, or if the atmospheric conditions or airmass change significantly in a single night.

***
# Wavelength Solution, Velocities, and Data Structure

The actual structure of the datacube consists of three axes: RA, Dec., and velocity with the RA and Dec. stored in J2000 FK5 coordinates and the velocity stored in km/s.  The "datacube" actually consists of multiple cubes, one for each spectral line, which could be thought of as a fourth axis.  The datacube code will output 3D cubes in this structure or images collapsed along the velocity axis for any chosen spectral line.

In order to build the datacube, the spectral lines you want to use for the cube must be specified in a line list.  You typically want to keep your line list limited only to the spectral lines you need as more lines will increase the computational resources necessary to build the cube.  Spectral line lists are stored in the _line_lists_ directory as _.dat_ files which consist of two tab separated columns like the following example:
```
1.5884880	H I 4-14
2.12183	H2 1-0 S(1)
2.166120	H I 4-7
2.1986	[Kr III]
2.2865	[Se IV]
```
The first column is the wavelength of the line in µm and the second column is a short text label which is used in the datacube building code to identify that individual line.  Information about the spectral lines for each slit is specified in the following columns in the datacube input file:
*  **Column 13**  
  Name of the spectral line list to use.
*  **Column 14**  
  Shift in velocity (in km/s) for all spectral lines for each slit.  This is where you enter the barycentric velocity correction.
*  **Column 15**  
  Here you can specify a file that shits the velocity of each individual spectral line.  Normally you don't want to do this so just leave this column as a dash, but it can be used to correct for imperfect wavelength solutions or other abnormalities.

In order to calculate velocities, the wavelength solution must be known.  Set column #8 in the input file to match the frame number for the wavelength solution you want to use for each slit in the slit-scan.  The wavelength solution can be calculated from the telluric lines in an A0V standard star spectrum, the OH emission lines in a sky spectrum, or even the ThAr arclamp for older data when IGRINS had its calibration unit installed.  In practice, the best wavelength solutions seem to be obtained when first "registering the sky" using OH sky lines from a sky spectrum, and then using that as an initial guess to then calculate the wavelength solution from telluric absorption lines in the A0V standard star spectrum.  Typically blocks of slits observed in the same night will use the same wavelength solution.

The datacube building code takes the wavelength solution and linearly interpolates the 2D spectrum for each spectral line in each slit from position-wavelength space to position-velocity space.  Typically, the range in velocities is set to +/- 100 km/s with a resolution of 1 km/s per spaxel.  This can be adjusted at the top of _make_datacube.py_ with the following variables:
```
velocity_range = 100.0 #Set range of velocity axis in datacube
velocity_res = 1.0 #Set size of pixel in velocity space
```
Increasing the size of the velocity range or making the velocity resolution finer will proportionally increase the computational time and memory requirements to run the code and the disk space taken up by the resulting fits files.

For an individual slit, interpolation for a spectral line from wavelength to velocity space looks like the following example of the 1-0 S(1) molecular hydrogen line seen in the Orion Bar where the position is the spatial axis along the IGRINS slit and the velocity is the specified velocity range that the spectral line is linearly interpolated to:

<img src="https://github.com/kfkaplan/plotspec/raw/master/wiki_images/pv-example.png"  width="75%" align="center">

The above example can be thought of as a slice of the datacube consisting of this single slit.

***
# Datacube flux calibration

Good science with a datacube requires the spatially resolved emission line flux ratios to vary smoothly across the entire cube, properly reflecting the actual spatially resolved flux ratios from the observed object in the sky.  The throughput of the atmosphere, telescope, and instrument is never exactly the same from observation to observation with slightly varying airmass and atmospheric conditions, especially with passing clouds, for each slit in a slit-scan.   Slits from different nights could have widely varying throughput from night to night.  Even exposure times can vary.  The solution to these problems is to carefully construct the datacube in such a way that the relative flux between every slit in the cube is scaled to match the other slits as they are placed into the cube one after another.  We are not talking about the relative flux calibration between different wavelengths which is explained above using A0V standard stars, but this is the relative flux calibration between all the different slits in a single datacube.

Even if you assume the throughput for each slit in the cube is identical, you must account for any variation in exposure times from slit to slit.  This is set in the following column in the input file:

* **Column 6**  
  Here you set the relative exposure time between each slit in the datacube.  If all exposure times are identical, set = 1.0.  If a slit has double the exposure time, set to 2.0.  If a slit has half the exposure time, set to 0.5.  The datacube building code will then scale the flux in each slit by the inverse of the number placed in this column.  It is also possible to use this scaling to manually flux calibrate the slits, if you don't want to do it automatically.

To use the automatic flux calibration you must set _flux_calibrate_ at the top of _make_datacube.py_ to True:
```
flux_calibrate = True #Turn on or off relative flux calibration
```
If no flux calibration is done, overlapping slits are still averaged together to maximize the signal-to-noise.

The flux calibration between all the slits in the datacube is done by summing up the flux in a specific emission line and then scaling the flux of that line for a slit being placed into the datacube to match the flux of previously placed spaxels in the cube.
The emission line should be bright enough that is observed in all the slits across the entire spatial extent of the datacube.  The emission line ideally should also be free of telluric absorption and other possible sources of contamination.  A range of velocities needs to be specified over which the chosen line will be summed over.  A signal-to-noise threshold must also be specified, below which spaxels will not be used in the scaling of the fluxes.
All this is set with the following variables at the top of _make_datacube.py:
```
flux_calibration_line = '1-0 S(1)' #Name of emission line to use for flux calibration, should be something bright!
flux_calibration_velocity_range = 10.0 #Range of velocities to collapse for flux calibration in +/- km/s
flux_calibration_s2n_thresh = 3.0 #Threshold for pixel S/N to be used for flux calibration
```

We will start by discussing placing a single slit-scan into a datacube and flux calibrating Slit 2 against Slit 1.  We will discuss more complicated configurations and the use of blocks later.  Slit 1 is the first slit listed in the input file, and is the first one placed into the datacube.  Slit 1 serves as the basis for Slit 2 to be flux calibrated to match.  Slit 1 should have a high S/N for the flux calibration line and be positioned so that Slit 2 and other subsequent slits spatially overlap with Slit 1.  A good choice for the Slit 1 position and PA is centered and perpendicular to the other slits in the slit-scan.  Slit 2 is the next slit, after Slit 1, listed in the input file.  Before Slit 2 is placed into the datacube, it must be flux calibrated to match Slit 1.  The code finds all spatially overlapping spaxels above the set S/N threshold.  The flux in the overlapping spaxels is summed for the chosen flux calibration emission line for both Slit 1 and Slit 2.  The ratio of the summed fluxes is then used to scale the flux of all spaxels for all emission lines Slit 2 to match the flux of the overlapping spaxels in Slit 1.  Slit 3, and all subsequent slits, are then placed into the cube and flux calibrated against previously placed slits following the order that the slits are listed in the input file.  Each slit will need to overlap at least one previously placed slit for the flux calibration to work properly.  In this way, a relative flux calibrated datacube is built up for a single slit scan.  You must be mindful of the order you list the slits in the input file.

<img src="https://github.com/kfkaplan/plotspec/raw/master/wiki_images/fluxcal_1.png"  width="15%" align="center">
<img src="https://github.com/kfkaplan/plotspec/raw/master/wiki_images/fluxcal_2.png"  width="30%" align="center">
<img src="https://github.com/kfkaplan/plotspec/raw/master/wiki_images/fluxcal_3.png"  width="35%" align="center">
<img src="https://github.com/kfkaplan/plotspec/raw/master/wiki_images/fluxcal_4.png"  width="18%" align="center">



Sets of slits can be organized into groups or **blocks**.  Each block is treated as it's own mini-datacube and the slits within a block are flux calibrated against each other independent of the slits in other blocks.  Once all blocks are individually flux calibrated, the blocks themselves are placed into the datacube in order of their block numbers, and flux calibrated against each other in the order they are numbered, similar to how the individual slits are flux calibrated.  Each block must spatially overlap, at least a little bit, previously placed  blocks in order for the flux calibration to work properly.   Blocks are a useful way to combine multiple overlapping slit-scans (even those taken on different nights), as seen in the diagram below.  In this way multiple slit-scans can be combined to create large datacubes.

<img src="https://github.com/kfkaplan/plotspec/raw/master/wiki_images/fluxcal_5.png"  width="100%" align="center">

To turn on using blocks for the flux calibration, set the _use_blocks_ variable at the top of _make_datacube.py_ to True.  Set it to False to not use blocks:
```
use_blocks = False #Use blocks for flux calibration (set in input file)?  If not using blocks, turn it off here to speed up datacube building
```
Note that using blocks is more processor and memory intensive so if you are not using them, set _use_blocks_ to False to speed up the datacube building code.

The block number each slit belongs to is specified in the column 16 of the input file:

*  **Column 16**  
  Flux calibration block number that each slit belongs to.  All the slits in a single block are flux calibrated against each other in the order listed in the input file, and then the blocks themselves are flux calibrated against one another in the order of their block numbers.   If there are no separate blocks, you usually just leave the block number equal to 1 in this column.

It is possible to get creative with how you place slits into the datacube to do your flux calibration.  Be mindful of the slit order and block numbers and make sure there is a enough S/N in overlapping spaxels to achieve a good relative flux calibration across the entire datacube.

***
# Set various parameters in make_datacube.py

```
#~~~~~~~~~~~~~~~MODIFY THESE PARAMETERS FOR IGRINS DATA~~~~~~~~~~~~~~~~
save.name('Datacube Name') #Name to save results as
#~~~~~~~~~~~~~~~~~~~~~READ INPUT FILE~~~~~~~~~~~~~~~~~~~~~~~~~~~
input_file = 'demo_datacube_input.dat'
input = ascii.read(input_file)
n_pointings = input['Date'].size
#~~~~~~~~~~~~~~~MODIFY THESE PARAMETERS FOR ASTROMETRY~~~~~~~~~~~~~~~~
velocity_range = 100.0 #Set range of velocity axis in datacube
velocity_res = 1.0 #Set size of pixel in velocity space
ra = 83.83205 #RA of center of reference slit pointing in decimal degrees
dec = -5.42417 #Dec of center of reference slit pointing in decimal degrees
reference_pointing_date = 20141125  #Night of pointing where the center of the slit is used to determine the RA and Dec. for the astrometry
reference_pointing_frameno = 120  #Frame number of pointing where center of the slit is used to determine the RA and Dec for the astrometry
flux_calibrate = True #Turn on or off relative flux calibration
subtract_continuum = False #Turn on or off continuum subtraction
use_blocks = False #Use blocks for flux calibration (set in input file)?  If not using blocks, turn it off here to speed up datacube building
fill_nans = True #Turn on or off filling nans
save_checks = True #Save pdfs of the output of each pointing (used for checking flux calibration, ect.)
flux_calibration_line = '1-0 S(1)' #Name of emission line to use for flux calibration, should be something bright!
flux_calibration_velocity_range = 10.0 #Range of velocities to collapse for flux calibration in +/- km/s
flux_calibration_s2n_thresh = 3.0 #Threshold for pixel S/N to be used for flux calibration
length_of_slit_on_sky = 15.0 #Length of the slit on the sky, in arcseconds, depends on the telescope IGRINS was on, here it is set for McDonald
```

***
# Setup input file

***
# Setup script to run datacube building code and save results