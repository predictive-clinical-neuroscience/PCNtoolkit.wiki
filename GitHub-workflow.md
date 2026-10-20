# Branch naming

We follow a simplified Gitflow workflow<sup>[1](https://nvie.com/posts/a-successful-git-branching-model/)</sup>. We call it simplified since we are using dev and master branches but not the pre-release branches. 

A new feature can take months be implemented and released. However, bug fixes should not wait for that long, we want to release them fast. For this reason we use the "backport" branch like NumPy does<sup>[2](https://numpy.org/devdocs/dev/development_workflow.html#backporting)</sup>. See the diagram below:

![PCNtoolkit branching model](images/branches.svg)

_Fig. 1: PCNtoolkit feature, dev, backport and master branches. Adapted from Driessen, V. (2010). A successful Git branching model. nvie.com. [https://nvie.com/posts/a-successful-git-branching-model/](https://nvie.com/posts/a-successful-git-branching-model/)_


# How to contribute code to the PCNtoolkit

1. Open an issue.
2. Fork the repository.
3. Make changes and commit your code.
4. Open a pull request to `dev`.
5. Request a review.
6. After approval, a maintainer merges the pull request into `dev`.
