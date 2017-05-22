### Bad Frames

The function `make_obs_db()` in [bokrmpipe.py](https://github.com/imcgreer/idmrm/blob/master/bok/bokrmpipe.py) takes a complete observing log (all Bok frames observed during SDSS-RM observing blocks) and produces [sdssrm-bok.fits](https://github.com/imcgreer/idmrm/blob/master/bok/config/sdssrm-bok.fits.gz). This final observing log contains only frames relevant to SDSS-RM and includes a `good` field. Individual bad frames are flagged in `make_obs_db()`.

Additionally, aggregate photometry of SDSS reference stars can be used to identify bad frames. The following routines are in [bokrmphot.py](https://github.com/imcgreer/idmrm/blob/master/bok/bokrmphot.py).

`aggregate_phot()` calculates mean and rms values for all stars in both filters across the full season.

`python bokrmphot.py --aggregate --lctable bokrmphot_sdssstars.fits --catalog sdss`

produces **agg_phot_sdssstars_all.fits**,**photsum_sdssstars_all.fits**:

```
In [5]: psum = bokrmphot.load_agg_phot('archive/run2data/photsum_sdssstars_all.fits')

In [6]: psum.info
Out[6]: 
<Table masked=True length=9700755>
    name      dtype  n_bad 
------------ ------- ------
  frameIndex   int32      0
       objId   int32      0
         mjd float64      0
      filter    str1      0
     aperMag float32 470842
  aperMagErr float32 470842
    aperFlux float32      0
 aperFluxErr float32      0
       flags   int32      0
aperFluxIvar float32      0
 aperMagIvar float32 470842
        dmag float64 470842
      chival float64 470842
        chi2 float64 470842
           n    bool      0
```

`find_star_outliers()` tags objects with |`chival`| > thresh (i.e., 10 sigma), then calculates the fraction of outlying objects in each frame, as well as the total chi-squared for that frame.

```
In [10]: frameStats,objStats = bokrmphot.find_star_outliers(psum)

In [14]: frameStats.info
Out[14]: 
<Table masked=True length=3148>
    name     dtype  n_bad
----------- ------- -----
 frameIndex   int32     0
          n   int64     0
    outlier   int64     0
       chi2 float64     0
outlierFrac float64    34
      rchi2 float64    34

In [15]: objStats.info
Out[15]: 
<Table masked=True length=48511>
    name     dtype  n_bad
----------- ------- -----
      objId   int32     0
     filter    str1     0
          n   int64     0
    outlier   int64     0
       chi2 float64     0
outlierFrac float64    68
      rchi2 float64    90
```

Then copy the frame summary statistics into **BokRMFrameList.fits**:

```
bokrmphot.update_framelist_withoutliers(frameStats)
```

and finally produce a table of summary statistics by object:

```
In [18]: bokrmphot.write_object_badlist(objStats,frameStats,'sdssPhotSummary.fits')
```

Uniformity of the photometry across the field. For g-band it is good:

![g-band reduced chi-sqrd](https://github.com/imcgreer/bokrm/wiki/img/gbandrchi2.png)


For i-band it is a little worse but not too bad. First version of i-band showed huge problems at the CCD level,
this was tracked down to bad frames. Solution was to mask bad frames **before** doing object statistics.

![i-band reduced chi-sqrd](https://github.com/imcgreer/bokrm/wiki/img/ibandrchi2.png)



### Notes on RM targets with bad (bold) or suspect photometry:

* 641,691 near edge of bright star halo
* **688** on bleed trail from bright star on CCD4
* **822** within halo of bright star

example SDSS stars with bad photometry:

* **7161** near glow at edge of CCD4 due to overflow from bright star
* **24190** on diff spike
* **682** blended