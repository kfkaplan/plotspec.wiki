## Plotspec requires the following applications that run from the command line
* Python (version 3.7 or later)
  * Anaconda (https://anaconda.org) is the recommended python environment.  Other python setups might work, but people have had issues in the past with other setups.
* DS9 (version 7.2 or later) for viewing results
  * http://ds9.si.edu/site/Home.html
* XPA for scripting DS9
  * https://github.com/ericmandel/xpa
  * On Mac OS use macports or brew to install.  Use apt-get to install for ubuntu.

## The following python libraries are required
* Astropy 
  * Install with conda
  * http://www.astropy.org/
* Pyregion
  * Install with pip 
  * https://pyregion.readthedocs.io/en/latest/
* pyds9
  * Install with pip
  * https://github.com/ericmandel/pyds9
* Pylab
  * Should come installed with anaconda, if not install with conda
  * http://wiki.scipy.org/PyLab
*Scipy 
  * Should come installed with anaconda, if not install with conda
  * http://www.scipy.org/
* Numpy
  * Should come installed with anaconda, if not install with conda
  * http://www.numpy.org
* Bottleneck 
  * Should come installed with anaconda, if not install with conda
  * http://berkeleyanalytics.com/bottleneck/
  * Not required, but highly recommended.  Set of fast numerical functions, greatly speeds up the code at various places