Welcome! This toolkit is is designed for multi-purpose tasks in clinical neuroimaging, including normative modelling, trend surface modelling in addition to providing implementations of a number of fundamental machine learning algorithms. If you use these tools, please consider to cite the references below

## Normative modelling

Normative modelling essentially involves fitting a regression function to predict centiles of variance in a response variable (e.g. a region of interest or other neuroimaging-derived measure) on the basis of a set of covariates (e.g. age, clinical scores, diagnosis) A conceptual overview of the approach can be found in [this publication](https://www.nature.com/articles/s41380-019-0441-1).

```
import pcntoolkit
from pcntoolkit.normative import estimate

# estimate a normative model
estimate("cov_train.txt", "resp_train.nii.gz", maskfile="mask.nii.gz", testresp="resp_test.nii.gz", testcov="cov_test.txt", alg="blr")
```


## References

[Marquand et al 2019](https://www.nature.com/articles/s41380-019-0441-1) Conceptualising mental disorders as deviations from normative functioning *Molecular Psychiatry* 24, p. 1415–1424