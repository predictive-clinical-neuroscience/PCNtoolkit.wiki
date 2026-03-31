## Tutorial Workflow

### 1. Create and run your notebook
1. Create a new Jupyter notebook in `examples/`
2. Run all cells so outputs are saved in the notebook

### 2. Set up your development environment
Follow the official guide:  
https://pcntoolkit.readthedocs.io/en/stable/pages/contributing.html#setting-up-your-local-development-environment

### 3. Install required dependencies
Install `pandoc` (required for conversion):
```bash
conda install -c conda-forge pandoc

### 4. Convert notebook to documentation format

Convert all example notebooks to .rst files:

`python doc/convert_notebooks.py`

### 5. Build and preview the website

Follow the guide to build the docs locally and check your changes:
https://pcntoolkit.readthedocs.io/en/stable/pages/contributing.html#building-the-website