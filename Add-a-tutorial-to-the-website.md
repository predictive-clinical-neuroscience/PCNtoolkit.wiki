## Tutorial Workflow

### 1. Create and run your notebook
1. Create a new Jupyter notebook in `examples/`
2. Run all cells so outputs are saved in the notebook
3. If you want to add an external png to the notebook, add it to the `doc/pages/images/` folder and link it to your notebook e.g. 
   ```bash
   ![Figure 1: blabla](../doc/pages/images/blabla.png)
   ```

### 2. Set up your development environment
Follow the [website guide](https://pcntoolkit.readthedocs.io/en/stable/pages/contributing.html#setting-up-your-local-development-environment)  


### 3. Convert notebook to documentation (.rst) format
1. Install `pandoc` (required for conversion):
   ```bash
   conda install -c conda-forge pandoc
   ```

2. Convert all example notebooks to .rst files:

   ```bash
   python doc/convert_notebooks.py
   ```

> Note: Never edit the .rst files but only the .ipynb files. The .rst are always automatically generated from the .ipynb files

> Note: `convert_notebooks.py` also makes sure external png's are displayed in the website

### 4. Build and check if you changes appear in the website

1. Add the new tutorial as a section (toctree) in doc\index.rst file

2. Follow the [website guide](https://pcntoolkit.readthedocs.io/en/stable/pages/contributing.html#building-the-website)

> Make sure your jupyter notebook has a title in the beginner otherwise it won't be built in the website, e.g., `# This is a beautiful title`
