**Local steps**

> If a new pretrained models migration was added in this release cycle, check that `introduced_in `in every new `@registry.register(...)` in `pcntoolkit/util/migration.py` matches the actual release version number.

1. Bump version: Edit `pyproject.toml,` e.g., change version = "1.1.2" to version = "1.2.0" (or whatever the new version is).

2. Edit `CHANGES ` file: Add major changes, minor changes and bug fixes.

3. Run `python render_citation.py` to generate the list of contributors: This list is generated in the `CITATION.cff` file which is then used by Zenodo and Github to create citations. The contributors include everyone who has contributed since the beginning, and they are ordered by how many lines of code each person has added, from most to least. For known contributors we add the affiliations too.

<img width="600" height="300" alt="Screenshot 2026-03-24 170015" src="https://github.com/user-attachments/assets/e750c418-783e-4633-ac34-9b12b353dabc" />

<br/><br/>

**GitHub steps: GitHub release, website, Zenodo**

4. Merge dev to master. This merge to master _triggers_ the webhook and rebuilds the stable website AND _triggers_ **a github action (`release.yml`) that performs steps 5 and 6**.

   > Note: Wait for the tests to pass and finish the merge of the PR from dev to master before going to the next steps. Otherwise you will tag and release the old `master` branch in the next step.

   > Note: To do even more "tests" we can run all the websites notebooks with the `run-notebooks` action. You can do that in the Actions tab and choose a dry run (=no commit):

   <img width="700" height="250" alt="image" src="https://github.com/user-attachments/assets/c85ef61f-4aad-45d1-8d84-be334b9e0a6d" />


5. Merge master back to dev. 

> Note: You may need to press the Merge button manually, since the GitHub Action does not have admin privileges.

6. Create a [GitHub Release](https://github.com/predictive-clinical-neuroscience/PCNtoolkit/releases/new): Here you can create a new tag that matches the released version (e.g., v1.2.0). Then paste the contents of the CHANGES file there too.

7. This release triggers [Zenodo](https://zenodo.org/records/19206920), which creates a new publication.

<br>

**PyPI steps**

For the steps below checkout to the `master` branch:

8. Build the Python package: Run `pip install build` and then `python -m build`. This creates dist/pcntoolkit-1.2.0.tar.gz and dist/pcntoolkit-1.2.0-py3-none-any.whl

9. Upload to PyPI: Run `pip install twine` and then `twine upload dist/*1.2.0*`. It will ask for your user's API token. 

> **Note 1**: To make an API token, go to your PyPI account settings and generate one, then create a file in `$HOME/.pypirc` (`$HOME/` is >`C:/Users/user` in Windows) and add the token in there:
>
>  ```bash
>    [pypi]
>     username = __token__
>     password = <add your token here>
>   ```

> **Note 2:** When you upload with `twine upload dist/*1.2.0*`, it is automatically checked what the package is in the .toml file and PyPI uploads it in the right project (in this case the PCNtoolkit PyPI project).

> **Note 3:** To make sure the release is ready to go, you can install the pcntoolkit in a new venv and run a BLR and HBR tutorial:
>
> ```bash
> conda create -n test_120 python=3.12
> conda activate test_120 
> ```
>
> Install packages:
>
>```bash
> conda install -c conda-forge m2w64-toolchain libpython # windows only
> pip install dist/pcntoolkit-1.2.0-py3-none-any.whl
> ```
>
> Once done, clean up with:
>
> ```bash
> conda deactivate
> conda remove -n test-env --all
> ```
<br>

**Dissemination**

10. It is a good practice to share the release in [Neurostars](https://neurostars.org/tags/c/announcements/6/pcntoolkit/1106) and inform users to upgrade the package with: `pip install --upgrade pcntoolkit`