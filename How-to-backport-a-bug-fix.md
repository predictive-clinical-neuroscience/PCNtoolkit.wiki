Backport a fix when it should reach users before the next feature release. Contributors do nothing different: every PR still goes to `dev`.

**Rules**

- Only bug fixes. No new features, API changes or new dependencies.
- Nothing goes on `master` that is not on `dev` first.
- Name the branch `<github-username>/backport-<PR number>`, e.g. `contsili/backport-560`.
- If the fix comes with a migration in `pcntoolkit/util/migration.py`:
  - set `introduced_in` to the patch version (e.g. `"1.3.1"`), not the next feature version, **before** merging into `dev`;
  - write the migration for the format of the last release (e.g. 1.3.0).

**Steps** (example: bug-fix PR #560, done in GitHub Desktop)

![Backport steps](images/backport.svg)

1. In GitHub Desktop, switch to `master`, press **Fetch origin** and **Pull**. Then **Branch → New branch**, name it `<github-username>/backport-560` (e.g. `contsili/backport-560`), based on `master`.

   > Note: Create this branch **before** cherry-picking. Otherwise the fix lands directly on your local `master`. Never push `master` directly.

2. Switch to `dev`, pull, and open the **History** tab. Right-click the commit `Merge pull request #560 …` → **Cherry-pick commit…** → choose `<github-username>/backport-560`.

   > Note: If GitHub Desktop reports conflicts, open the files, adapt the fix to the older code on `master`, then continue the cherry-pick.

   > Note: If it reports files that "do not exist on master", the PR builds on code that is not released yet. Abort the cherry-pick: this PR cannot be backported.

3. **Push origin**, then **Create Pull Request** with base `master`, title `Backport #560: <PR title>` and description `Backport of #560`. Wait for the tests, then merge it. This does **not** create a release.
4. The `release.yml` action then opens the "Merge master back to dev" pull request. Merge it **right away**. Syncing straight away avoids conflicts later.

   > Note: If this pull request conflicts, always keep the `dev` version. `dev` already contains the fix.

   > Note: You may need to press the Merge button manually, since the GitHub Action does not have admin privileges.

To release the collected fixes, see [How to make a release → Patch release](How-to-make-a-release#patch-release-bug-fixes-only).
