__TOC__


== Requirements ==

* DS9 (version 7.2 or later) for displaying 2D spectra.
* XPA for scripting DS9.
* Python (version 2.7).    It is highly recommended to use Anaconda (https://www.anaconda.com/download/) to install python and manage your python libraries.  Note: currently plotspec is not compatible python 3.  If you need it compatible with python 3, please contact me.
* The following python libraries which can be installed and updated via conda, pip, macports, etc.
** Astropy (http://www.astropy.org/)
** Pyregion (https://pyregion.readthedocs.io/en/latest/)
** Pylab (http://wiki.scipy.org/PyLab)
** Scipy (http://www.scipy.org/)
** Numpy (http://www.numpy.org)
** Bottleneck (http://berkeleyanalytics.com/bottleneck/) - Optional.  Might speed up code.

== Installing ==
You can clone this github repo  <code>git clone git@github.com:kfkaplan/plotspec.git</code> or download a zip file of plotspec here: (https://github.com/kfkaplan/plotspec/archive/master.zip).
Once you have made a copy of the code, place it in your favorite directory. 

Once the code has been copied to your computer open up plotspec.py and modify the following global variables near the top of the code to match your setup:

* **pipeline_path** - Set this to the directory of the IGRINS Pipeline (PLP), needed to read in the reduced spectra.
* **scratch_path** - This is a directory where plotspec.py will create and store various temporary files.  Can be set to plotspec's own directory if desired, but you might want to put it somewhere else to avoid clutter.
* **default_wave_pivot** - Cut in wavelength space between overlapping orders when sitching orders together, 0.0 is blue side, 1.0 is red side, 0.5 is in the middle.  Currently it set to 0.85, but you can modify it.
* **set_velocity_range** - Positive and negative edge in velocity space (km/s) for interpolating lines onto position-velocity diagrams.  Default +/- 100 km/s.
* **set_velocity_res** - Resolution of velocity grid in km/s, on which all lines are interpolated onto. Default set to 1 km/s.
* **block** - Number of pixels used in the window (or block) for the running median smoothing filter for continuum subtraction or normalization, currently set to 750 but you can modify if you wish to tweak the continuum subtraction or smoothing done inside plotspec.
* You can ignore the cosmic ray global variables unless you want to try the (experimental) cosmic ray removal routine.  Use at own risk.


== Libraries ==
Plotspec consists of several libraries which are called with python scripts.  The user creates the python script(s) which then call the plotspec libraries to analyze their various science targets.
These are the python libraries that come with plotspec.  There are only a few.
*plotspec.py - This is the main library, and will need to be imported for any script you want to make.  It handles reading in 1D and 2D spectra, telluric correction, relative flux calibration, line lists, creation of position-velocity maps, and extraction of line fluxes.
*h2.py - This library is designed to handle reading in line fluxes from molecular hydrogen (H2) rovibrational transitions, turning line fluxes into rovibrational level populations, analyzing, and plotting the results.  It is mainly designed for my own research but if you are interested in using it for your own IGRINS observations of H2, let me know and I can show you how to use it.

# Set filepaths
