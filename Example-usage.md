To run SE++ from my ASDF-support branch, you will first need to run the instructions at: https://github.com/embray/SourceXtractorPlusPlus/wiki/Developing-on-SourceXtractor---in-Conda (or any other means you can get it to build) to make sure you can get SE++ to build and run.

Additional, make sure to:

1. Clone my fork of the repository (`git@github.com:embray/SourceXtractorPlusPlus.git`) not the official one
2. Make sure you have the [asdf](https://github.com/embray/SourceXtractorPlusPlus/tree/asdf) branch checked out (it should be the default if you `git clone` directly)

Here we will demonstrate a barebones example of how to run SE++ and test it with ASDF files, as well as provide a bit of documentation for ASDF support works.

## Config file

SourceXtractor++ usually runs with a configuration file, though if you don't provide one I believe it can run without.  Here is an example config file you can use:

```
# sepp.conf

# Assoc catalog file
#assoc-catalog=

# Assoc columns to specify x/ra,y/dec[,weight] (the index of the first column is 1)
assoc-columns=1,2

# Assoc mode [FIRST, NEAREST, MEAN, MAG_MEAN, SUM, MAG_SUM, MIN, MAX]
assoc-mode=NEAREST

# Assoc radius (Always in pixels of the detection image)
assoc-radius=2

# Assoc catalog filter setting: ALL, MATCHED, UNMATCHED
assoc-filter=ALL

# List of columns indices in the assoc catalog to copy on match (the index of the first column is 1).
assoc-copy=

# Assoc coordinates type: PIXEL, WORLD
assoc-coord-type=PIXEL

# Column containing the source radius (in reference frame pixels)
assoc-source-sizes=-1

# Column containing the source half width (in reference frame pixels)
assoc-source-half-widths=-1

# Column containing the source half height (in reference frame pixels)
assoc-source-half-heights=-1

# Default source size (in reference frame pixels)
assoc-default-pixel-size=5

# Column containing the group id
assoc-group-id=-1

# Text file containing the assoc columns configuration
#assoc-config=

# Prints the assoc configuration and quits
assoc-test=0

# Scale factor for AUTO (Kron) photometry
auto-kron-factor=2.5

# Minimum radius for AUTO (Kron) photometry
auto-kron-min-radius=3.5

# Background mesh cell size to determine a value.
background-cell-size=64

# Background median filter size
smoothing-box-size=3

# Path to save the model fitting check image
check-image-model-fitting=

# Path to save the model fitting residual check image
check-image-residual=

# Path to save the background check image
check-image-background=

# Path to save the variance check image
check-image-variance=

# Path to save the segmentation check image
check-image-segmentation=

# Path to save the background check images for measurement images
check-image-measurement-background=

# Path to save the variance check images for measurement images
check-image-measurement-variance=

# Path to save the partition check image
check-image-partition=

# Path to save the grouping check image
check-image-grouping=

# Path to save the filtered check image
check-image-filtered=

# Path to save the thresholded check image
check-image-thresholded=

# Path to save the SNR check image
check-image-snr=

# Path to save the auto aperture check image
check-image-auto-aperture=

# Path to save the aperture check image
check-image-aperture=

# Path to save the PSF check image
check-image-psf=

# Path to save the ML detection check images
check-image-ml-detection=

# Enables the cleaning of sources (removes false detections near bright objects)
use-cleaning=0

# min. # of pixels above threshold
cleaning-minimum-area=3

# The core threshold level
core-threshold-value=0

# The minimum pixel area for partitioning
core-minimum-area=0

# Activate core threshold partitioning
partition-corethreshold=0

# Path to save the moffat debug image (VERY SLOW)
debug-image-moffat=

# Path to save the model fitting window check image
check-image-fitting-window=

# Background value to be subtracted from the detection image.
#background-value=

# Detection threshold above the background.
detection-threshold=1.5

# Segmentation algorithm to be used (LUTZ, TILES or ML (a ONNX-format model must be provided))
segmentation-algorithm=LUTZ

# Is filtering used
segmentation-use-filtering=1

# Loads a filter
segmentation-filter=

# Lutz sliding window size (0=disable)
segmentation-lutz-window-size=0

# BFS algorithm max source x/y size (default=1000)
segmentation-bfs-max-delta=1000

# ONNX model to use with machine learning segmentation
segmentation-ml-model=

# Probability threshold for ML detection
segmentation-ml-threshold=0.9

# Path to a fits format image to be used as detection image.
#detection-image=

# Path to a fits format image to be used as coordinates reference only.
#reference-image=

# Detection image gain in e-/ADU (0 = infinite gain)
#detection-image-gain=

# Detection image flux scale
#detection-image-flux-scale=

# Detection image saturation level (0 = no saturation)
#detection-image-saturation=

# Interpolate bad pixels in detection image
detection-image-interpolation=1

# Maximum number if pixels to interpolate over
detection-image-interpolation-gap=5

# The FITS file containing the external flag, several images can be provided, replace * by any identifier (ex. use numbers)
#flag-image-*=

# The combination type of the external flag (OR, AND, MIN, MAX, MOST)
#flag-type-*=

# min. # of pixels above threshold
detection-minimum-area=3

# Enables the use of attractors for partitioning
use-attractors-partition=0

# Fraction of flux defining each element of the flux_radius vector
flux-fraction=0.5

# Grouping algorithm to be used [none|overlap|split|moffat].
grouping-algorithm=SPLIT

# Maximum number of sources in a single group (0 = unlimited)
#grouping-hard-limit=<Unknown type j>

# Threshold used for Moffat grouping.
grouping-moffat-threshold=0.02

# Maximum distance (in pixels) to be considered for grouping
grouping-moffat-max-distance=300

# Number of samples to take from the growth curve
flux-growth-samples=64

# Magnitude zero point calibration
magnitude-zero-point=0

# Measurements python configuration file
python-config-file=

# Parameters to pass to Python via sys.argv
#python-arg=

# Maximum memory used for image tiles cache in megabytes
tile-memory-limit=512

# Image tiles size in pixels
tile-size=256

# Maximum number of iterations allowed for model fitting
model-fitting-iterations=1000

# Least squares engine
model-fitting-engine=gsl

# Scaling factor for the rendering of models (e.g. 2 = twice the resolution)
sampling-scale-factor=1

# Size of maximum fit area before downsampling (in pixels, one side)
#sampling-max-fit-size=<Unknown type m>

# Number of worker threads (-1=automatic, 0=disable all multithreading)
thread-count=-1

# Limit the size of the internal queues
thread-max-queue-size=1000

# activates/deactivates multithreshold partitioning
partition-multithreshold=1

# # of thresholds
partition-threshold-count=32

# min area in pixels to consider partitioning
partition-minimum-area=3

# min contrast of for partitioning
partition-minimum-contrast=0.005

# The file to store the output catalog
output-catalog-filename=catalog.txt

# The format of the output catalog, one of ASCII, FITS or FITS_LDAC (default: FITS)
output-catalog-format=ASCII

# The output properties to add in the output catalog
output-properties=PixelCentroid

# Write to the catalog after this number of sources have been processed (0 means once at the end)
output-flush-size=100

# Delay the output of some sources to ensure a deterministic order
output-flush-sorted=1

# Path to a directory that contains the plugins
plugin-directory=

# Defines a plugin to load (without file extension). Can be used multiple times.
# plugin=

# Random number generator seed
#rng-seed=<Unknown type j>

# Psf file (PSFEx/psfStack/image/NOPSF).
#psf-filename=

# Generate a gaussian PSF with the given full-width half-maximum (in pixels)
#psf-fwhm=

# Generate a gaussian PSF with the given pixel sampling step size
#psf-pixel-sampling=

# X- and Y-size of the vignet.
vignet-size=15,15

# Default pixel value for the vignet data
vignet-default-pixval=nan

# Path to a fits format image to be used as weight image.
weight-image=

# Is the weight map provided as absolute values or relative to background.
weight-absolute=0

# Weight image type [none|background|rms|variance|weight].
weight-type=none

# Weight map scaling factor.
weight-scaling=1

# Threshold for pixels to be considered bad pixels. In same units as weight map.
#weight-threshold=

# Use object symmetry to replace pixels above the weight threshold for photometry.
weight-use-symmetry=1

# Log level: FATAL, ERROR, WARN, INFO, DEBUG
log-level=INFO
# Log file
#log-file
```

This is actually almost the same as the default config file that you can output by calling:

```sh
$ sourcextractor++ --dump-default-config
```

with two minor differences:

1. I set `output-catalog-filename=catalog.txt` for convenience, but you can also override this at the command-line
2. I set `output-catalog-format=ASCII`: The default is `FITS` which outputs to a FITS table; obviously writing an ASCII file is easier for visual inspection of the output

## Generate test "observations"

Here is a trivial Python script that just writes a small "image" with a few single-pixel bright sources, just for test purposes.  You could of course make some more realistic test files:

```python
# test_sources.py

import numpy as np
import asdf
from astropy.io import fits

# Create an image with 3 bright spots
image = np.zeros((100, 100), dtype=np.float32)
image[20, 30] = 100.0
image[50, 50] = 200.0
image[70, 80] = 150.0


def make_asdf():
    tree = {
        "science_data": image,
        "meta": {
            "description": "Simple synthetic test image"
        }
    }

    with asdf.AsdfFile(tree) as fobj:
        fobj.write_to('test_image.asdf')


def make_fits():
    hdu = fits.PrimaryHDU(image)
    hdu.writeto("test_image.fits", overwrite=True)


if __name__ == '__main__':
    make_asdf()
    make_fits()
```

This makes both a FITS file and an ASDF file for the same arrays.

## Run

You can run SE++ on these files like:

```sh
$ sourcextractor++ --config sepp.conf --detection-image test_image.asdf
```

If it runs successfully it will output `catalog.txt` like:

```# Column: pixel_centroid_x double (pixel) - X-position of the object in the detection image
# Column: pixel_centroid_y double (pixel) - Y-position of the object in the detection image

# pixel_centroid_x pixel_centroid_y

                31               21
                51               51
                81               71
```

You could also try running it on `test_image.fits` and confirm that it returns the same results.

## Using less trivial ASDF files

One complication of ASDF as compared to FITS is that there is not "obvious" way to "find" a detection image in a given ASDF file, as it might be specific to local conventions.  Of course, FITS can suffer from this problem as well--ASDF at least allows defining schemas for conventions.  But SE++ can't or won't necessarily understand what conventions are in use.

The way it works with FITS files it will just take the first PRIMARY or IMAGE HDU it finds that contains a 2- or 3-dimensional array, of any kind.  In fact, if you pass it a multi-extension FITS file with multiple images it will run over all the HDUs unless you specify which one to use (more on that below).

With ASDF files it will do something similar, but it only considers `!core/ndarray` objects defined at the *top level* of the YAML tree.  So for example if your image is under `roman/data` it won't be found.

Therefore, the path within the tree under which an image can be found can also be placed in `[]` after the filename, similar to the IRAF convention for selecting FITS HDUs.  For example:

```
--detection-image=roman_l3.asdf[roman/data]
```

For a future version it will probably be useful to add a new configuration option for specifying the path or paths under which to find arrays within an ASDF file (not just for images, but other things like weights).  It will also be important to be able to specify the paths for WCS data associated with an image.