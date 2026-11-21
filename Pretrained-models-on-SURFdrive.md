# Uploading a model

The 3 steps you should do when uploading a new model in SURFDrive (see below for more details for each step):

![Upload steps](images/pretrained_upload_steps.svg)


## 1. Folder structure

```
braincharts_v1.x.x_release2/
└── sMRI/
    └── BLRw_ct_DES/
        ├── changelog.md                      ← what changed in each version
        ├── 1.0/                              ← the version
        │   ├── README.md                     ← model info for this version
        │   └── BLRw_ct_DES_67K_89sites.zip
        └── 1.1/                              ← new version, more subjects
            ├── README.md
            └── BLRw_ct_DES_70K_90sites.zip
```

* Never overwrite an existing version folder. Make a new one.
* Also do not change the name of the model folder e.g., keep it `BLRw_ct_DES/`

## 2. README.md

Purpose: what a user needs to know to decide if transfer is an option. Data details only, nothing technical.

Copy, paste and fill in:

```markdown
# <model name> <version>

Paper: <link>
Analysis code: <link to GitHub>
Report issues: https://github.com/predictive-clinical-neuroscience/PCNtoolkit/issues
Forum: https://neurostars.org/tag/pcntoolkit

## Model
* Response variables:
* Covariates:
* Batch effects:
* Algorithm:
* PCNtoolkit version:

## Dataset
* Training set: <number>
* Age range:
* Cohorts (<number>):
* Sites (N):
* Preprocessing software:

## Additional info (optional)
<!-- Anything else users should know. Examples: -->
* QC excluded: <number>
* QC threshold:
* Diagnoses excluded:
* Sex coding: <e.g. 1 is M, 0 is F)
```

<details>
<summary>Example: FA models</summary>

```
**Paper:** https://www.sciencedirect.com/science/article/pii/S0006322325013794

**Github:** https://github.com/ramonacirstian/fa_normative_modeling

**Report issues:** https://github.com/predictive-clinical-neuroscience/PCNtoolkit/issues

**Forum:** https://neurostars.org/tag/pcntoolkit

**Model**
* Response variables: Fractional Anisotropy (FA) - 48 white matter tracts (JHU atlas)
* Covariates: Age
* Batch effects:  Sex, Site, dummy-coded Race (alternative models exclude Race)
* Algorithm: Bayesian linear regression with SinhArcsinh warp
* PCNtoolkit version: 1.1.2

**Dataset**
* Training set: 24,916
* Age range: 0.04 to 100 years
* Cohorts (5): HCP Baby, HCP Development, HCP Young Adult, HCP Aging, UK Biobank
* Sites (19): UKB_11025, UKB_11027, UKB_11026, HCPYA_Washington, HCPD_UCLA, HCPD_WashU, HCPD_Harvard, HCPA_3002, HCPA_3004, HCPB_UMN, HCPA_3003, HCPD_UMinn, HCPB_UNC, HCPA_3005, UKB_11028, HCPEP_3010, HCPEP_3011, HCPEP_3012, HCPEP_3013
* Preprocessing software: TBSS v1.0

**Additional info**
* QC excluded: 1
* QC threshold: Z-scores > 4 SD
```

</details>

## 3. changelog.md

IMPORTANT: When you delete a version, say why in `changelog.md`.

```markdown
## 1.0 (2026-09-29)
First version (67K, 89 sites).

## 1.1 (2026-10-15)
Added 3K subjects from 1 new site (70K, 90 sites).

## 1.0 removed (2026-11-01)
Reason: QC error in site X. Use 1.1.

```

# Using a model 

* Use the `fetch_models` function from PCNtoolkit in your analysis
* Users never type a SURFdrive path. Only `fetch_models` knows the paths, so if folders change we fix it once for everyone.

![How fetch_models works](images/pretrained_fetch_models.svg)

