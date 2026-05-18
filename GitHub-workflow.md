# Branch naming

We follow a simplified Gitflow workflow. We call it simplified since we are using dev, hotfix ad master branches but not the release branches. For more info see: https://nvie.com/posts/a-successful-git-branching-model/ and the diagram below:


![PCNtoolkit branching model](images/branches.png)

_Fig. 1: PCNtoolkit feature, dev, hotfix and master branches. Adapted from Driessen, V. (2010). A successful Git branching model. nvie.com. [https://nvie.com/posts/a-successful-git-branching-model/](https://nvie.com/posts/a-successful-git-branching-model/)_


# How to contribute code to the PCNtoolkit

1. Open an issue.
2. Create a branch and name it `<github-username>/<short-feature-description>`. For example, if your username is `ilovepcntoolkit` and you are updating this wiki page, use `ilovepcntoolkit/update_github_workflow`.
3. Make changes and commit your code
3. Open a pull request to `dev`.
4. Request a review.
5. Merge the pull request into `dev` after approval from the maintainers.