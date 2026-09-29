How to upload a pretrained model to SURFdrive. Why we do it this way: [Pretrained models on SURFdrive: design decisions](Pretrained-models-on-SURFdrive-design-decisions).

## Upload

![Upload steps](images/pretrained_upload_steps.svg)

* Never overwrite an existing version folder. Make a new one.
* When you delete a version, say why in `changelog.md`.

## Folder structure

```
pcn-models/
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

## README.md

Purpose: what a user needs to know to decide if transfer is an option. Data details only, nothing technical.

Copy, paste and fill in:

```markdown
# <model name> <version>

Paper: <link>

## Model
* Target metric:
* Regions of interest:
* Covariates:
* PCNtoolkit version:

## Dataset
* Total sample (N):
* Training set (N):
* Test set (N):
* QC excluded (N):
* Age range:
* Cohorts (n):
* QC exclusion threshold:
* Subjects with extreme diagnoses removed:   ← only if relevant
```

<details>
<summary>Example: FA models</summary>

**Paper:** https://www.sciencedirect.com/science/article/pii/S0006322325013794

**Model**
* Target metric: Fractional Anisotropy (FA)
* Regions of interest: 48 white matter tracts (JHU atlas)
* Covariates: Age, Sex, Site, dummy-coded Race (alternative models exclude Race)
* PCNtoolkit version: 1.1.2

**Dataset**
* Total sample (N): 24,915
* Training set (N): 12,457
* Test set (N): 12,457
* QC excluded (N): 1
* Age range: 0.04 to 100 years
* Cohorts (5): HCP Baby, HCP Development, HCP Young Adult, HCP Aging, UK Biobank
* QC exclusion threshold: Z-scores > 4 SD

</details>

## changelog.md

Newest first:

```markdown
## 1.0 removed (2026-11-01)
* Reason: QC error in site X. Use 1.1.

## 1.1 (2026-10-15)
* Added 3K subjects from 1 new site (70K, 90 sites).

## 1.0 (2026-09-29)
* First version (67K, 89 sites).
```

## Download

![How fetch_models works](images/pretrained_fetch_models.svg)

Users never type a SURFdrive path. Only `fetch_models` knows the paths, so if folders change we fix it once for everyone.

Script: TODO: link
