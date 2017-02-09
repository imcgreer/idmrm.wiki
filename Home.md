This repository tracks the image processing pipeline and analysis code for the SDSS-RM Bok imaging.

### Organization:

* [bokrmpipe.py](https://github.com/imcgreer/bokrm/blob/master/bokrmpipe.py) - dispatches processing steps to the [bokpipe](https://github.com/legacysurvey/rapala/wiki/bokpipe) module. Processing steps can be executed from Makefiles associated with each observing season and described in the [README](https://github.com/imcgreer/bokrm/blob/master/README.md).
* [bokrmphot.py](https://github.com/imcgreer/bokrm/blob/master/bokrmphot.py) - performs aperture photometry on various input catalogs and contains various photometry analysis routines.
* [bokrmgnostic.py](https://github.com/imcgreer/bokrm/blob/master/bokrmgnostic.py) - diagnostic routines
* [bokrmfigs.py](https://github.com/imcgreer/bokrm/blob/master/bokrmfigs.py) - plotting routines

### Analysis:

* [Photometric Scatter](https://github.com/imcgreer/bokrm/blob/master/notebooks/BokPhotAnalysis.ipynb) comparing various pipeline versions/runs.
* [Color Terms](https://github.com/imcgreer/bokrm/blob/master/notebooks/BokColorTerms.ipynb) derived for Bok<->SDSS.
* [[Outlier Flagging|outliers]]
