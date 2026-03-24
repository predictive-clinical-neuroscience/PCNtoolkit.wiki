1. Bump version: Edit `pyproject.toml,` e.g., change version = "1.1.2" to version = "1.2.0" (or whatever the new version is).
2. Edit `CHANGES ` file: Add major changes, minor changes and bug fixes.
3. Run `python render_citation.py` to generate the list of contributors: This list is generated in the `CITATION.cff` file which is then used by zenodo and Github to create citations. The contributors include everyone who has contributed since the beginning, and they are ordered by how many lines of code each person has added, from most to least. For known contributors we add the affiliations too.
<img width="932" height="458" alt="Screenshot 2026-03-24 170015" src="https://github.com/user-attachments/assets/e750c418-783e-4633-ac34-9b12b353dabc" />
4. 