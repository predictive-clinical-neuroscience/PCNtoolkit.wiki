### 1. Create and run your notebook
1. Create a new Jupyter notebook in `examples/`
2. Run all cells so outputs are saved in the notebook
> Note: Do not add external png's in jupyter notebooks as they can not be displayed in the website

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

> Note1: Never edit the .rst files but only the .ipynb files. The .rst are always automatically generated from the .ipynb files

This step also copies the Jupyter notebooks into the `doc/` folder without any printed output. The notebooks can then be downloaded directly from the website with a click of a button.

### 4. Build and check if you changes appear in the website

1. Add the new tutorial as a section (toctree) in doc\index.rst file

2. Follow the [website guide](https://pcntoolkit.readthedocs.io/en/stable/pages/contributing.html#building-the-website)

<br>

#### And last but not least, some advice from a fellow programmer:

1. Make sure your Jupyter notebook has a title in the beginning, otherwise it won't be built in the website, e.g., `# This is a beautiful title`

2. In the ipynb, always keep headings in order: # → ## → ###. Don’t skip or reverse levels (like # → ### → ##), or the website will display titles and subtitles incorrectly.

3. In the ipynb, always add an empty line before bullet points to make sure they are displayed in the website correctly.

4. In the ipynb, when adding manually an image keep its descriptions under 60 characters, e.g., `![Fig. 1: z-diff score](../doc/_static/zdiff.png)`. Longer ones get split over two lines during conversion and the image disappears from the website.

5. Add `;` at the end of every `fit` and `predict` call to avoid printing large outputs that clutter the notebook: 
 
   ```python
   baseline_model.fit_predict(train_all, test_all);
   ```

6. Set `progressbar=False` to prevent progress output from cluttering the notebook when HBR is running:  

   ```python
   template_hbr = HBR(
       name="template",
       cores=16,
       progressbar=False,
       draws=1500,
       tune=500,
       chains=4,
       nuts_sampler="nutpie",
       likelihood=likelihood,
   )
   ```

7. Do not rename the ipynb's e.g., keep `12_federated_learning.ipynb` as it is. Links on the website, Google indexing, and internal notebook references all depend on this filename. Renaming it will break those links.  

   > TODO: find a better way to manage internal notebook references (e.g., using global constants?).