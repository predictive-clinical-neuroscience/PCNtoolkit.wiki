# Branch naming

We follow a simplified Gitflow workflow. We call it simplified since we are using dev and master branches but not the release branches. Bug fixes that cannot wait for the next feature release are copied ("backported") from dev to master. For more info see: https://nvie.com/posts/a-successful-git-branching-model/ and the diagram below:

```mermaid
%%{init: {'gitGraph': {'mainBranchName': 'master'}}}%%
gitGraph
  commit id: "release" tag: "v1.3.0"
  branch dev
  commit id: "work"
  branch user/big-feature
  commit id: "feature 1/2"
  checkout dev
  commit id: "fix A"
  checkout master
  branch backport-A
  cherry-pick id: "fix A"
  checkout master
  merge backport-A
  checkout dev
  merge master id: "sync A"
  checkout user/big-feature
  commit id: "feature 2/2"
  checkout dev
  commit id: "fix B"
  checkout master
  branch backport-B
  cherry-pick id: "fix B"
  checkout master
  merge backport-B
  checkout dev
  merge master id: "sync B"
  checkout master
  commit id: "version 1.3.1" tag: "v1.3.1"
  checkout dev
  merge master id: "sync 1.3.1"
  merge user/big-feature
  checkout master
  merge dev tag: "v1.4.0"
  checkout dev
  merge master id: "sync 1.4.0"
```

_Fig. 1: PCNtoolkit feature, dev, backport and master branches. Fixes A and B are merged into dev, copied to master, and synced back into dev right away. They ship in patch release 1.3.1 while the big feature waits for 1.4.0. Adapted from Driessen, V. (2010). A successful Git branching model. nvie.com. [https://nvie.com/posts/a-successful-git-branching-model/](https://nvie.com/posts/a-successful-git-branching-model/)_


# How to contribute code to the PCNtoolkit

1. Open an issue.
2. Create a branch and name it `<github-username>/<short-feature-description>`. For example, if your username is `ilovepcntoolkit` and you are updating this wiki page, use `ilovepcntoolkit/update_github_workflow`.
3. Make changes and commit your code
3. Open a pull request to `dev`.
4. Request a review.
5. Merge the pull request into `dev` after approval from the maintainers.


# How to backport a bug fix to master (maintainers)

Backport a fix when it should reach users before the next feature release. Contributors do nothing different: every PR still goes to `dev`.

**Rules**

- Only bug fixes. No new features, API changes or new dependencies.
- Nothing goes on `master` that is not on `dev` first.
- If the fix comes with a migration in `pcntoolkit/util/migration.py`:
  - set `introduced_in` to the patch version (e.g. `"1.3.1"`), not the next feature version, **before** merging into `dev`;
  - write the migration for the format of the last release (e.g. 1.3.0).

**Steps** (example: PR #560 is merged into `dev`)

1. Copy the fix onto a new branch from `master`:

   ```bash
   git fetch origin
   git switch -c <github-username>/backport-560 origin/master
   git cherry-pick -m 1 -x $(gh pr view 560 --json mergeCommit -q .mergeCommit.oid)
   ```

   > Note: Drop `-m 1` if the PR was squash-merged.

   > Note: If the cherry-pick conflicts, adapt the fix to the older code on `master`, then `git add <files>` and `git cherry-pick --continue`.

2. Open a pull request to `master` and wait for the tests:

   ```bash
   git push -u origin <github-username>/backport-560
   gh pr create --base master --title "Backport #560: <PR title>" --body "Backport of #560."
   ```

3. Merge the pull request into `master`. This does **not** create a release.
4. Merge the "Merge master back to dev" pull request that the `release.yml` action opens, **right away**. Syncing straight away avoids conflicts later.

   > Note: If this pull request conflicts, always keep the `dev` version. `dev` already contains the fix.

   > Note: You may need to press the Merge button manually, since the GitHub Action does not have admin privileges.

To release the collected fixes, see [How to make a release → Patch release](How-to-make-a-release#patch-release-bug-fixes-only).
