## WARNING:  The current form of these instructions are mostly old and out of date.  If you are planning on using it to learn how to run plotspec, please contact Kyle Kaplan (kfkaplan@email.arizona.edu)

# plotspec
Python code for analyzing reduced 1D and 2D IGRINS spectra

plotspec.py is a python library for viewing and analyzing 1D and 2D spectra for spatially resolved extended objects (ie. nebulae) outputted by the IGRINS Pipeline (PLP) https://github.com/igrins/plp/wiki.
Plotspec includes the built in ability to build datacubes from slit scans of extended objects.

This code is actively being developed so please send all questions and bug reports to kfkaplan@email.arizona.edu. If you work with IGRINS spectra of extended objects, use this code, and would like to contribute to the development of this code, let me know and I can add you to the github repository.

* [Requirements](#requirements)
* [Installing](#installing)
* [Classes and Methods](#Classes and methods for scripting)

# Requirements

* DS9 (version 7.2 or later) for displaying 2D spectra.
* XPA for scripting DS9.
* Python (version 2.7).  It is highly recommended to use Anaconda (https://www.anaconda.com/download/) to install python and manage your python libraries.
* The following python libraries which can be installed and updated via conda, pip, macports, etc.
  * Astropy (http://www.astropy.org/)
  * Pyregion (https://pyregion.readthedocs.io/en/latest/)
  * Pylab (http://wiki.scipy.org/PyLab)
  * Scipy (http://www.scipy.org/)
  * Numpy (http://www.numpy.org)
  * Bottleneck (http://berkeleyanalytics.com/bottleneck/) - Not required, but highly reccomended.  Set of fast numerical functions, greatly speeds up the code at various places
  
# Installing
You can clone this github repo or download a zip file of plotspec here: (https://github.com/kfkaplan/plotspec/archive/master.zip).
Once you have made a copy of the code, place it in your favorite directory.  Once the code has been copied to your computer
open up plotspec.py and modify the following global variables near the top of the code to match your setup:
* **pipeline_path** - Set this to the directory of the IGRINS Pipeline (PLP), needed to read in the reduced spectra.
* **scratch_path** - This is a directory where plotspec.py will create and store various temporary files.  Can be set to plotspec's own directory if desired, but you might want to put it somewhere else to avoid clutter.
* **default_wave_pivot** - Cut in wavelength space between overlapping orders when sitching orders together, 0.0 is blue side, 1.0 is red side, 0.5 is in the middle.  Currently it set to 0.85, but you can modify it.
* **set_velocity_range** - Positive and negative edge in velocity space (km/s) for interpolating lines onto position-velocity diagrams.  Default +/- 100 km/s.
* **set_velocity_res** - Resolution of velocity grid in km/s, on which all lines are interpolated onto. Default set to 1 km/s.
* **block** - Number of pixels used in the window (or block) for the running median smoothing filter for continuum subtraction or normalization, currently set to 750 but you can modify if you wish to tweak the continuum subtraction or smoothing done inside plotspec.
* You can ignore the cosmic ray global variables unless you want to try the (experimental) cosmic ray removal routine.  Use at own risk.


# Libraries 
Plotspec consists of several libraries which are called with python scripts.  The user creates the python script(s) which then call the plotspec libraries to analyze their various science targets.
These are the python libraries that come with plotspec.  There are only a few.
* **plotspec.py** - This is the main library, and will need to be imported for any script you want to make.  It handles reading in 1D and 2D spectra, telluric correction, relative flux calibration, line lists, creation of position-velocity maps, and extraction of line fluxes.
* **h2.py** - This library is designed to handle reading in line fluxes from molecular hydrogen (H2) rovibrational transitions, turning line fluxes into rovibrational level populations, analyzing, and plotting the results.  It is mainly designed for my own research but if you are interested in using it for your own IGRINS observations of H2, let me know and I can show you how to use it.


# Setting up a script
Each script imports the plotspec.py library and the following variables

from plotspec import * #Import plotspec library
import h2 #Import H2 library, if needed

#Data info
save.name('IC 2003') #Name of science target, sets directory name for saving results
date = 20151031 #Night of science observation
frameno = 77 #Frame number of science observation
stdno = 87 #Frame number of standard star 
waveno = 78 #Frame to use for wavelength calibration
ncapture_lines = lines('neutron_capture_species.dat', delta_v = 0.0)
H2_lines = lines('h2_all.dat', delta_v=0.0) #Load specific H2 line list for M 1-11
ohno = 85 #Sky difference frame if you want to try to subtract OH residuals
B = 5.649 #B and V magnitudes of standard A0V star, used for reddening correction of the standard star
V = 5.648

The following classes and methods are for the user to create scripts for reading in, viewing, and analyzing the IGRINS 1D and 2D spectra.

## makespec 
Read in reduced spectrum from PLP outputted fits files.  This creates a spec1d or spec2d object depending on the dimension of spectrum being read in.  You should never have to make spec1d or spec2d objects manually.  See spec1d and spec2d below for the methods of each.
* **arguments**
  * **date** - String of date of observation (ex. '20141023')
  * **band** - String containing letter of near-IR band (ex. 'H' or 'K')
  * **waveno** - Integer for frame number of sky frame used by the PLP to correct wavelength calibration using OH lines.  This is first frame for 'sky' specified in the PLP recipe file and is used to read in the wavelength calibration (ex. 104)
  * **frameno** - Integer for first frame number of the science frame you want to read in (ex. 120) as specified in the PLP recipe file
  * **std=False** - Set *std=True* if you want to read in a normalized A0V standard star spectrum, for later use in telluric correction and relative flux calibration
  * **twodim=False** - Set *twodim=True* to read in the 2D spectrum insteaed of 1D spectrum.
  * **s2n=False** - Set *s2n=True* if you want to read in the S/N instead of flux for a 1D spectrum (note: PLP does not currently output S/N for 2D spectra)
 
  
## spec1d
Class for viewing and analyzing 1D IGRINS spectra.  The class *makespec* will by default make a spec1d object.

* **methods**
	* **subtract_continuum(show=False)** - Apply a running median to estimate the continuum then subtracts the continuum from the flux.  Set *show=True* to plot the flux before and after the continuum subtraction along with the continuum that is subtracted.
	* **combine_orders(wave_pivot=default_wave_pivot)** - Stitches orders together into one long spectrum with variable name *combospec*.  User can set *wave_pivot* manually to shift where the cut is made in wavelength space of overlapping orders
	* **plot()** - Make simple plot of 1D spectrum
	* **plotlines(linelist, threshold=0.0, model='', rows=5):)** - More advanced plot of 1D spectrum.  Lines are labeled from the inputted *linelist*.  Setting *threshold* will make the plot only label lines above that fraction of the tallest line's flux.  If you would like to read in a separate model/synthetic spectrum for comparison to the IGRINS spectrum, set *model* to the path of a text file containing the model 
* **variables**
	* **n_orders**
	* **orders**
	* **combospec**

## spec2d
* **methods**
 	* **subtract_continuum(show=False)**
		* **combine_orders(wave_pivot=default_wave_pivot)** - 
		* **plot(self, spec_lines, pause = False, close = False)**
* **variables**
	* **n_orders**
	* **orders**
	* **slit_pixel_length**

## lines

# Example script