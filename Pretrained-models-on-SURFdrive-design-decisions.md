The rationale behind the decisions presented in: [Pretrained models on SURFdrive](Pretrained-models-on-SURFdrive) (taken in the PCN lab meeting of 2026-09-29).

## SURFdrive
* Protected storage accepted by the university; Dutch standard.
* 1 TB of space.
* We already know how to use it.
* Alternatives: GitHub, OSF and Zenodo have storage limits. Hugging Face is overkill: a commercial platform that many neuroscientists don't know and would need to learn.

## One zip per version
* Takes less storage space (e.g. voxelwise models).
* One file to upload.
* Users download the whole model anyway, because PCNtoolkit needs all of it to load the model.

## README per version
* Users can decide if transfer is an option without opening the model.

## Version folders
* Existing (e.g. published) papers keep working when a new version is added.

## changelog.md
* A simple version control strategy.
* Lets `fetch_models` explain why a version was deleted.

## fetch_models
* Users give no paths. They only call `fetch_models`, which we control.
* If folders change, we fix the script once for everyone.
