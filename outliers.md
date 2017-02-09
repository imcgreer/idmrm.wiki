### Bad Frames

The function `make_obs_db()` in [bokrmpipe.py](https://github.com/imcgreer/bokrm/blob/master/bokrmpipe.py) takes a complete observing log (all Bok frames observed during SDSS-RM observing blocks) and produces [sdssrm-bok.fits](https://github.com/imcgreer/bokrm/blob/master/config/sdssrm-bok.fits.gz). This final observing log contains only frames relevant to SDSS-RM and includes a `good` field. Individual bad frames are flagged in `make_obs_db()`.

Additionally, aggregate photometry of SDSS reference stars can be used to identify bad frames. The following routines are in [bokrmphot.py](https://github.com/imcgreer/bokrm/blob/master/bokrmphot.py).

`aggregate_phot()` calculates mean and rms values for all stars in both filters across the full season.

`python bokrmphot.py --aggregate --lctable bokrmphot_sdssstars.fits --catalog sdss`

produces **agg_phot_sdssstars_all.fits**,**photsum_sdssstars_all.fits**:

```
In [3]: psum = bokrmphot.load_agg_phot('photsum_sdssstars_all.fits')

In [4]: psum.info
Out[4]: 
<Table masked=True length=9700755>
   name     dtype  n_bad 
---------- ------- ------
frameIndex   int32      0
     objId   int32      0
       mjd float64      0
    filter    str1      0
       mag float32 470842
       err float32 470842
      flag   int32      0
      ivar float32 470842
      dmag float64 470842
    chival float64 470842
      chi2 float64 470842
         n    bool      0
```

`find_star_outliers()` tags objects with |`chival`| > thresh (i.e., 10 sigma), then calculates the fraction of outlying objects in each frame, as well as the total chi-squared for that frame.

`find_star_outliers()` -> **framestats.fits**, **starstats.fits**

Then copy framestats into BokRMFrameList.fits...
`update_framelist_withoutliers()`

`write_object_badlist()` -> sdssPhotSummary.fits

Notes on RM targets with bad (bold) or suspect photometry:

* 641,691 near edge of bright star halo
* **688** on bleed trail from bright star on CCD4
* **822** within halo of bright star

example SDSS stars with bad photometry:

* **7161** near glow at edge of CCD4 due to overflow from bright star
* **24190** on diff spike
* **682** blended