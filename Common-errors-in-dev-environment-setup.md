## 1. Python or `pip` not found after creating a conda environment

Always specify a Python version when creating your conda environment. Without it, no Python interpreter is installed and commands like `pip install` will fail.

```bash
# Wrong
conda create -n ptk-dev

# Correct
conda create -n ptk-dev python=3.12
```

---

## 2. `pip` not running even though it is installed

You need to add it to the `PATH`:

```bash
# Find the folder that pip is installed
which pip 
```

Add the path printed by `which pip` to your shell config (`~/.bashrc` or `~/.zshrc`):

```bash
# Open the shell config
nano ~/.zshrc
```

Add this line in the shell config:
`export PATH="/path/to/pip:$PATH"`


Then reload your terminal.

---

## 3. Fork and create new branches always from the `dev` branch, not `master`

All active development happens on `dev` and all pull requests should point to it. `master` is the branch released to PyPI and only the maintainers should touch it.