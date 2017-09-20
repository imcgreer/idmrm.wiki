This page provides instructions for processing the 2017 Bok data from scratch.

### Organize Raw Data

The first step is to organize all the raw data into an appropriate location. Each night should have a directory of the form utYYYYMMDD. For my setup I have a "master" raw directory that contains compressed images, and a "cached" directory that contains the uncompressed versions. This makes reprocessing faster. The master raw directory is tracked in the Makefile:

```
ifndef BOKRMARCHIVE
    BOKRMARCHIVE := $(HOME)/data/observing/Bok/90Prime/RM
endif
```

and the cached raw directory is kept in the environment variable `$BOK90PRIMERAWDIR`:

```
Raw> echo $BOK90PRIMERAWDIR 
/home/ian/data/projects/SDSS-RM/Raw
Raw> ls -1 $BOK90PRIMERAWDIR 
sdssrm-allbok.fits
ut20131222
ut20140114
ut20140115
...
```

### Generate observations database

Next we need the observations database, which is a FITS table with one entry per image file. This database is constructed by scraping the contents of the `$BOKRMARCHIVE` directory structure. It automatically appends new entries to the existing table, which is kept in `$BOK90PRIMERAWDIR/sdssrm-allbok.fits`. After all new images have been added to this table, a subset of the table is constructed that contains only the images needed for the RM program (i.e., any non-RM data caught up in the scrape are discarded). The result is stored in `config/sdssrm-bok.fits`. 

If necessary, you should update `config/badheaders.txt` to fix any missing/incorrect header information.

The command to generate these files is:

```
make obsdb XARGS=-R
```

where the `-R` is needed to rebuild the database by scraping for new files. At this point it is good to check that the new database matches your expectation by comparing `config/sdssrm-bok.fits` and `config/sdssrm-bok.fits.gz`, where the latter is the (untouched) previous version. If everything looks good, run `gzip config/sdssrm-bok.fits` and overwrite the existing file, then do `git commit config/sdssrm-bok.fits.gz` to save the new version.

See this [checkin](https://github.com/imcgreer/idmrm/commit/254226693d78b3a398e29ccb1c8285b159db2409) for the completion of the above steps. Also this [update](https://github.com/imcgreer/idmrm/commit/98edaf1f57c0b244bd799b278844d93bb19a990e) shows the marking of a bad exposure and associated database update.

### Update sky background database

The generation of super-sky flats from the science images selects the images with the lowest sky background which are less likely to be affected by scattered light (TODO: would be better to use RMS). The file `data/bokrm_skyadu.fits` contains sky measurements in ADU taken from the raw images, after overscan subtraction to remove the mean bias level. This database is used by the sky flat selection code (`SkyFlatSelector` in `bokrmpipe.py`) and thus needs to be updated when new images are added. This can be accomplished with:

```
python bokrmgnostic.py --calcsky data/bokrm_skyadu.fits
```

This also updates the file `data/bokrm_skysum.txt`, which provides for each night the number of images in each filter, and the mean, min, and max sky values from the images, e.g.:

```
...
20170405   i   18     4918.3     4596.0     5185.0
20170412   g   64    17257.8    15980.8    21860.6
20170412   i   73     8183.5     7838.8     8667.0
...
```

This [checkin](https://github.com/imcgreer/idmrm/commit/cf205fadaf6ce3b585f595e53f1f665dbbac9a35) shows the addition of the sky values measured from 2017 images.

### Create a Makefile

The pipeline is designed to process one season's worth of data at a time, mainly because some of the configuration parameters change from year to year. The root `Makefile` contains all the processing-related make targets, while yearly Makefiles are used to set up individual configurations. The default `UTARGS` variable in individual Makefiles constrains the observations to only data from that year.

The main differences are:
1. In 2014/5, the bias ramp feature on CCD3 was particularly strong. It is removed with the `--rampcorr` option given to the `proc1` step. In >= 2016 this option is turned off.
2. In >= 2016, on some amps saturation results in an overflow of pixel values, wrapping around from ~65K ADU to values like ~100ADU. The `--fixsaturation` option searches for these wraparound pixels and sets them to 65K.
3. In >= 2016 the bias residuals after overscan subtraction are quite small, so `--nobiascorr` is used to turn off 2D bias subtraction.
4. In >= 2016 the number of science images is much smaller and it per-night sky flats are too noisy. The solution is to make a master sky flat for the entire season using `SKYFLATARGS := --masterskyflat`. This is less accurate and could be addressed by including BASS g-band images in the sky flat construction.

This [checkin](https://github.com/imcgreer/idmrm/commit/66fb5843043a380765158707bfe3e8fee9a6ae1d) adds the 2017 Makefile.

### Process images!

In theory, everything is now set up to run the pipeline, and one could just do:

```
make all_detrend
```

which is the default target in `Makefile`. In practice, you probably want to run the steps individually and check the intermediate results. The steps are:
1. `make initproc XARGS="--updatecaldb"` - do overscan subtraction of all images and generate 2D biases and dome flats. The `--updatecaldb` argument rebuilds the database that contains information about the calibration date (flats and biases) and is needed to recognize the new calibration data.
2. `make badpix` - copy in master bad pixel masks. Only necessary if they aren't present already.
3. `make proc1` - apply bias and flat correction, combine into 4-ccd images with inter-amp gain corrections.
4. `make makeillum` - generate illumination correction images for each night.
5. `make flats` - generate sky flats and fringe masters
6. `make proc2` - apply illumination, sky flat, and fringe corrections, and sky subtraction

The `make flats` steps performs intermediate processing steps in a `tmp/` directory in the output location. After this step is completed the data in this directory can be deleted.

### Check the results

A handy tool for looking at images is `bokfits2im.py`, which creates PNG format (or any format supported by matplotlib) images from the FITS MEF files, converting the 4-ccd images into a single focal plane image. A good visualization of the illumination correction images is, e.g.,:

```
for f in Illum2017*.fits; \
  do bokfits2im --nbin 8 --interval fixed --imrange 0.9,1.1 --contrast 0.9 --cmap hot_r $f; \
done
```

Science images can be generated with `make images`, which outputs the results to the `images/` subdirectory in the output location.

An important thing to check is the inter-amp and inter-ccd gain corrections, which are used to balance the focal plane to a common zeropoint (roughly, what's actually being balanced is the sky background and thus the surface brightness of the sky).

The command
```
python bokrmgnostic.py --checkgains --outfile bok_gain_vals.pdf
```

produces a multi-page PDF with each page corresponding to a given observing night. The top four panels show the individual CCD gain corrections, while the bottom 16 panels show the amp corrections. The points are individual measurements and the lines are the trends used to smooth out the variations. See example [here](https://github.com/imcgreer/idmrm/blob/master/bok/data/bok_gain_vals.pdf).