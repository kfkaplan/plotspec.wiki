Written by Kyle Kaplan April 24, 2018

Previous versions of this code have major issues which should be now addressed with the latest version.  If you have any questions or encounter issues please contact Kyle Kaplan (kfkaplan@email.arizona.edu) for help.

***
# Introduction

Using the datacube building code, multiple IGRINS pointings of extended emission line objects (i.e. nebulae) with slightly different positions can be combined into single flux calibrated 3D datacubes reminiscent of the channel maps frequently used in radio and sub-mm astronomy.

***
# Install

The datacube code relies on the plotspec.py python library for processing IGRINS emission line data.  Download the latest version of the code and datacube building demo from:
https://github.com/kfkaplan/plotspec

Plotspec and the datacube code are designed to run in python 2.7.  It is recommended that you run the code in an anaconda python environment.  Other python setups might work but people have had issues in the past using something besides anaconda.  

The code requires following python library dependencies:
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

***
# Parts of the datacube building code

The datacube building code consists of the following parts, here following the naming of the parts of the demo.

* **datacube_demo.py**  
  Script for creating and processing a datacube.  It loads the datacube making library into memory, creates the datacube, and is where the user specifies the various fits files to save.
* **make_datacube.py**  
  Python datacube making library.  Imported by datacube_demo.py.  User sets important variables at top of library.
* **demo_datacube_input.dat**  
  Text input file specifying all the details for the IGRINS pointings that will be used to construct the datacube.
* **plotspec.py**  
  Python library imported by make_datacube.py that has the various classes and definitions used to analyze 2D  IGRINS data.

***
# Datacube geometry

***
# Datacube flux calbiration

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