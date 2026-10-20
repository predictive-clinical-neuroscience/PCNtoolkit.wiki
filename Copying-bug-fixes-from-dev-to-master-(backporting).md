Backporting is the process of copying new bug fixes from the `dev` branch to the `master` branch to prepare for a fast release.

![Backporting bug fixes from dev to master](images/branches_backporting.svg)

**Steps**

   > Note: If the fix comes with a migration in `pcntoolkit/util/migration.py`:
   > - set `introduced_in` to the patch version (e.g. `"1.3.1"`), not the next feature version, **before** merging into `dev`;
   > - write the migration for the format of the last release (e.g. 1.3.0).

1. Create a branch based on `master`. Name the branch `<github-username>/backport-<PR number>`, e.g. `contsili/backport-560`.

   > Be careful not to push any changes to `master` directly. We only change it via PRs.

2. Switch to `dev` and cherry-pick the commit with the bug fixes onto `<github-username>/backport-<PR number>`.

3. **Create Pull Request** from `<github-username>/backport-<PR number>` to `master`. Wait for the tests, then merge it. This does **not** create a release.

4. The `release.yml` action then opens the "Merge master back to dev" pull request. Merge it **right away**. Syncing straight away avoids conflicts later.

   > Note: If this pull request conflicts, always keep the `dev` version. `dev` already contains the fix.
