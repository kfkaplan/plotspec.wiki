Written by Kyle Kaplan April 24, 2018

Previous versions of this code have major issues which should be now addressed with the latest version.  If you have any questions or encounter issues please contact Kyle Kaplan (kfkaplan@email.arizona.edu) for help.

***
# Introduction

Using the datacube building code, multiple IGRINS pointings of extended emission line objects (i.e. nebulae) with slightly different positions can be combined into single flux calibrated 3D datacubes reminiscent of the channel maps frequently used in radio and sub-mm astronomy.

***
# Install

The datacube code relies on the plotspec.py python library for processing IGRINS emission line data.  Download the latest version of the code and datacube building demo from:
https://github.com/kfkaplan/plotspec

Plotspec and the datacube code are designed to run in python 2.7.  It is recommended that you run the code in an anaconda python environment.  Other python setups might work but people have issues in the past with this.   The code requires following python library dependencies:
* astropy (usually comes with anaconda)
* bottleneck (you probably need to install)
* pylab (usually comes with python)
* scipy (usually comes with python)
* numpy (usually comes with python)
* matplotlib (usually comes with python)


***

