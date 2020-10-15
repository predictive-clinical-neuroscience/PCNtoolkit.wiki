Welcome! This toolkit is is designed for multi-purpose tasks in clinical neuroimaging, including normative modelling, trend surface modelling in addition to providing implementations of a number of fundamental machine learning algorithms. If you use these tools, please consider to cite the references below

## Normative modelling

Normative modelling essentially involves fitting a regression function to predict centiles of variance in a response variable (e.g. a region of interest or other neuroimaging-derived measure) on the basis of a set of covariates (e.g. age, clinical scores, diagnosis) A conceptual overview of the approach can be found in [this publication](https://www.nature.com/articles/s41380-019-0441-1).

```
import pcntoolkit
import os
import sys
#from pcntoolkit.normative import estimate
sys.path.append('/home/preclineu/andmar/sfw/PCNtoolkit/pcntoolkit')
from normative import estimate

#wdir = '/home/mrstats/andmar/py.sandbox/normative_nimg'
##wdir = '/Users/andre/data/normative_nimg'
#maskfile = os.path.join(wdir, 'mask_3mm_left_striatum.nii.gz')
#respfile = os.path.join(wdir, 'shoot_data_3mm_n50.nii.gz')
#covfile = os.path.join(wdir, 'covariates_basic_n50.txt')
#cvfolds = 2

# with test covariates
wdir = '/home/preclineu/andmar/py.sandbox/normative_nimg'
##wdir = '/Users/andre/data/normative_nimg'
maskfile = os.path.join(wdir, 'mask_3mm_left_striatum.nii.gz')
respfile = os.path.join(wdir, 'shoot_data_3mm_n500.nii.gz')
covfile = os.path.join(wdir, 'covariates_basic_n500.txt')
testresp = os.path.join(wdir, 'shoot_data_3mm_last100.nii.gz')
testcov = os.path.join(wdir, 'covariates_basic_last100.txt')
estimate(covfile, respfile, maskfile=maskfile, testresp=testresp, testcov=testcov,alg="blr")#, configparam=4)
```


## References

[Marquand et al 2019](https://www.nature.com/articles/s41380-019-0441-1) Conceptualising mental disorders as deviations from normative functioning *Molecular Psychiatry* 24, p. 1415–1424