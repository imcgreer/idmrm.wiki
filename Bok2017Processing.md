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