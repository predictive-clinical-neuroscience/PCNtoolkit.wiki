# Common errors when setting up the dev environment

## 1. Python not found after creating a conda environment

Always specify a Python version when creating your conda environment. Without it, no Python interpreter is installed and commands like `pip install` will fail.

```bash
# Wrong
conda create -n ptk-dev

# Correct
conda create -n ptk-dev python=3.11
```

---

## 2. `pip` not found or not on PATH

After activating your environment, check that pip is available:

```bash
pip --version
which pip   # macOS/Linux
where pip   # Windows
```

**Windows:** Re-run the Python installer and check **"Add Python to PATH"**.

**macOS/Linux:** Add the path printed by `which pip` to your shell config (`~/.bashrc` or `~/.zshrc`):

```bash
export PATH="/path/printed/by/which/pip:$PATH"
```

Then reload with `source ~/.bashrc` (or `~/.zshrc`).

---

## 3. Fork from the `dev` branch, not `main`

All active development happens on `dev`. When forking or creating a branch, make sure to base it on `dev` — that is the branch your pull request will target.
