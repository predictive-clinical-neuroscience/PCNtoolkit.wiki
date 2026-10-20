# Branch naming

We follow a simplified Gitflow workflow<sup>[1](https://nvie.com/posts/a-successful-git-branching-model/)</sup>. We call it simplified since we are using dev and master branches but not the pre-release branches. Bug fixes that cannot wait for the next feature release are copied ("backported") from dev to master, so we can release them more often. This is the backporting strategy that NumPy also uses<sup>[2](https://numpy.org/devdocs/dev/development_workflow.html#backporting)</sup>. See the diagram below:

![PCNtoolkit branching model](images/branches.svg)

_Fig. 1: PCNtoolkit feature, dev, backport and master branches. Adapted from Driessen, V. (2010). A successful Git branching model. nvie.com. [https://nvie.com/posts/a-successful-git-branching-model/](https://nvie.com/posts/a-successful-git-branching-model/)_


# How to contribute code to the PCNtoolkit

1. Open an issue.
2. Fork the repository.
3. Make changes and commit your code.
4. Open a pull request to `dev`.
5. Request a review.
6. After approval, a maintainer merges the pull request into `dev`.
