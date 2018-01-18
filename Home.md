This repository tracks the image processing pipeline and analysis code for the SDSS-RM Bok imaging. See [[Bok2017Processing]] for a worked example.

### Organization:

* [bokrmpipe.py](https://github.com/imcgreer/idmrm/blob/master/bok/bokrmpipe.py) - dispatches processing steps to the [bokpipe](https://github.com/legacysurvey/rapala/wiki/bokpipe) module. Processing steps can be executed from Makefiles associated with each observing season and described in the [README](https://github.com/imcgreer/idmrm/blob/master/README.md).
* [bokrmphot.py](https://github.com/imcgreer/idmrm/blob/master/bok/bokrmphot.py) - performs aperture photometry on various input catalogs and contains various photometry analysis routines.
* [bokrmgnostic.py](https://github.com/imcgreer/idmrm/blob/master/bok/bokrmgnostic.py) - diagnostic routines
* [bokrmfigs.py](https://github.com/imcgreer/idmrm/blob/master/bok/bokrmfigs.py) - plotting routines

### Data Model:
See description [here](https://github.com/imcgreer/bokrm/wiki/img/SDSS-RM_Photometry_Data_Model.pdf),
source file is  [here](https://github.com/imcgreer/bokrm/wiki/img/SDSS-RM_Photometry_Data_Model.odt).

### Analysis:

* [Photometric Scatter](https://github.com/imcgreer/idmrm/blob/master/notebooks/BokPhotAnalysis.ipynb) comparing various pipeline versions/runs.
* [Color Terms](https://github.com/imcgreer/idmrm/blob/master/notebooks/BokColorTerms.ipynb) derived for Bok<->SDSS.
* [[Outlier Flagging|outliers]]
