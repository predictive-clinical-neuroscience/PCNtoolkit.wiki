# Uploading a model

The 3 steps you should do when uploading a new model in SURFDrive (see below for more details for each step):

![Upload steps](images/pretrained_upload_steps.svg)


## 1. Folder structure

```
braincharts_v1.x.x_versioned/
├── models/
│   └── anat/                                            ← modality folder: e.g., anat = sMRI
│       ├── README.md                                    ← names and values used in this modality
│       └── meas-thickness_atlas-DES_alg-BLRw/
│           ├── CHANGES.md                               ← what changed in each version
│           ├── 1.0/                                     ← the version
│           │   ├── README.md                            ← model info for this version
│           │   └── meas-thickness_atlas-DES_alg-BLRw.zip
│           └── 1.1/                                     ← new version, more subjects
│               ├── README.md
│               └── meas-thickness_atlas-DES_alg-BLRw.zip
└── correlation_matrices/                                ← same layout, for longitudinal models
    └── anat/
        └── meas-thickness_atlas-DES_corrmat/
```

* Never overwrite an existing version folder. Make a new one.
* Also do not change the name of the model folder e.g., keep it `meas-thickness_atlas-DES_alg-BLRw/`
* Put exactly one zip in each version folder, with the same name as the model folder.

<details>
<summary> <strong>Standardised BIDS-like naming</strong> </summary>

```
meas-<measure>_atlas-<atlas>[_extracov-<extra>][_sw-<software>][_ref-<population>][_desc-<variant>]_alg-<algorithm>
```

| Key   | Meaning                               | Values                                                          |
|-------|---------------------------------------|-----------------------------------------------------------------|
| meas  | What is modelled                      | thickness, area, SCvolume, GMvolume, WMvolume, jacobian, fa, fc |
| atlas | How the brain is divided into regions | DES, DK, aseg, JHU, Yeo17, vox (voxelwise models)               |
| alg   | Algorithm                             | BLRw, HBRSHASHb                                                 |

* Volumes: `SCvolume` = subcortical, `GMvolume` = grey matter, `WMvolume` = white matter.

Optional keys:

| Key      | Meaning                                                    | Example values          |
|----------|------------------------------------------------------------|-------------------------|
| extracov | Extra covariates or batch effects beyond age, sex and site | race, eTIV              |
| sw       | Software that produced the input measures                  | FS7, FastSurfer2, ANTs2 |
| ref      | Reference population, if not the lifespan sample           | infant, elderly, MDD    |
| desc     | Any other detail, not covered by the keys above            | unsmoothed              |

* Models have no suffix. Correlation matrices end in `_corrmat` and have no `alg` key: `meas-<measure>_atlas-<atlas>_corrmat`.

</details>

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
* Training set: <number of scans>
* Age range:
* Preprocessing software:
* Cohorts (<number>):
* Sites (N):

## Additional info (optional)
<!-- Anything else users should know. Examples: -->
* QC excluded: <number>
* QC threshold:
* Diagnoses excluded:
* Sex coding: <only if coded as numbers, e.g. 1 is M, 0 is F>
```

<details>
<summary>Example: FA models</summary>

```
# meas-fa_atlas-JHU_alg-BLRw 1.0

Paper: https://www.sciencedirect.com/science/article/pii/S0006322325013794
Analysis code: https://github.com/ramonacirstian/fa_normative_modeling
Report issues: https://github.com/predictive-clinical-neuroscience/PCNtoolkit/issues
Forum: https://neurostars.org/tag/pcntoolkit

## Model
* Response variables: 48 white matter tracts (JHU atlas), mean Fractional Anisotropy (FA)
* Covariates: age
* Batch effects: sex, site
* Algorithm: Bayesian linear regression with SinhArcsinh warp
* PCNtoolkit version: 1.1.2

## Dataset
* Training set: 24,913 scans
* Age range: 0.17 to 100 years
* Preprocessing software: TBSS v1.0
* Cohorts (6): HCP Baby, HCP Development, HCP Young Adult, HCP Aging, HCP Early Psychosis, UK Biobank
* Sites (19): UKB_11025, UKB_11027, UKB_11026, HCPYA_Washington, HCPD_UCLA, HCPD_WashU, HCPD_Harvard, HCPA_3002, HCPA_3004, HCPB_UMN, HCPA_3003, HCPD_UMinn, HCPB_UNC, HCPA_3005, UKB_11028, HCPEP_3010, HCPEP_3011, HCPEP_3012, HCPEP_3013

## Additional info
* QC excluded: 1
* QC threshold: Z-scores > 4 SD
```

</details>

## 3. CHANGES.md

IMPORTANT: When you delete a version, say why in `CHANGES.md`.

```markdown
## 1.0 (29-09-2026)
* First version (67,720 scans, 89 sites).

## 1.1 (15-10-2026)
* Added 3K subjects from 1 new site (70,720 scans, 90 sites).

## 1.0 removed (01-11-2026)
* Reason: QC error in site X. Use 1.1.
```

# Using a model 

* Use the `fetch_model` function from PCNtoolkit in your analysis
* Users never type a SURFdrive path. Only `fetch_model` knows the paths, so if folders change we fix it once for everyone.

![How fetch_model works](images/pretrained_fetch_model.svg)

<details>
<summary><b>Future migration: git + git-annex + versioned storage</b></summary>

**What changes**
- We remove two folder layers and user browses only the latest model:
  `models/sMRI/meas-thickness_atlas-DES_alg-HBRSHASHb.zip` and `..._README.md` 
- `CHANGES.md` is dropped. Version history moves to git: one commit and one tag per release.
- current READMEs describing the model become machine-readable JSON sidecars (`<model_name>.json`, BIDS-style). It can be generated mostly from `normative_model.json` by a script, easy to review and and check automatically. Keep in mind that it is more restricted though, e.g. needs specific fields so that the scripts and checks work well.
- The files is tracked by GitHub. The zips themselves are stored in a versioned S3 bucket (e.g. SURF Object Store) that shows only the latest version and keeps older ones (SURFdrive cant do that, that is why we need S3 bucket with versioning e.g., how OpenNeuro does it).
- New models and versions come in as pull requests. A maintainer reviews and publishes.
- If the models per modality become too many, then add one more folder layer with the measure eg, models/anat/**area**/meas-area...

**Why**
- Open to the wider community: anyone can propose a model through a PR (easy to do: they add new model in a drive folder and share it in the PR + add a new readme, no need for them to use git annex)
- Cleaner browsing, less nesting
- Moving away from personal SURFdrive account that will close when employee leave the RUMC
- Review before anything is published
- Diffs of READMEs and models in every PR
- Existing DataLad/git-annex tools for downloading, checksums and old versions

**How, without disrupting users**
- `fetch_model(name, version)` keeps working: only the download links in the registry change.
- Model names and version numbers stay the same.
- Every existing version is replayed as its own commit, using its `CHANGES.md` entry as the commit message, its release date, and a tag.
- The current SURFdrive share stays online, read-only, with a README pointing to the new location.

**Prerequisite:** a public, versioned S3 bucket (ask Radboudumc IT / SURF).

</details>