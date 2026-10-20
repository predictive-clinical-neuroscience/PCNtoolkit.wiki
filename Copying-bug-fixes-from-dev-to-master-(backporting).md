Backporting is the process of copying new bug fixes from the `dev` branch to the `master` branch to prepare for a fast release.

![Backporting bug fixes from dev to master](images/branches_backporting.svg)

**Steps**

> Note: If the fix comes with a migration in `pcntoolkit/util/migration.py`:
> - set `introduced_in` to the patch version (e.g. `"1.3.1"`), not the next feature version, **before** merging into `dev`;
> - write the migration for the saved model format of the last release (e.g. 1.3.0) and not the saved model format that is built to be released in the next feature release (e.g. 1.4.0)

1. Create a branch based on `master`. Name the branch `<github-username>/backport-<PR number>`, e.g. `contsili/backport-560`.

   > Be careful not to push any changes to `master` directly. We only change it via PRs.

2. Switch to `dev` and cherry-pick the commit with the bug fixes onto `<github-username>/backport-<PR number>`.

   > To get all the code merged from a PR, you can cherry-pick its merge commit, e.g. `Merge pull request #<PR number> …`.

3. Create a pull request from `<github-username>/backport-<PR number>` to `master`. Wait for the tests, then merge it.

4. Open a PR from `master` to `dev`.

   > Note: If this pull request conflicts, always keep the `dev` version. `dev` already contains the fix. 
