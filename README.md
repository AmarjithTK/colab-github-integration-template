# Google Colab & GitHub Integration Template

A boilerplate repository structure and Jupyter Notebook template designed to streamline working between local environments (like VS Code) and Google Colab, without breaking file paths or requiring constant manual uploads.

## Why use this template?

When working on Data Science or Machine Learning projects, you often write code locally and run heavy computations on Google Colab. The main pain points are usually:
- Different working directories (`/content/repo-name/` vs `./`).
- Having to manually upload CSVs or dependencies to Colab.
- Absolute paths breaking on different machines.

This template solves that by:
1. Keeping a consistent file structure.
2. Treating GitHub as the source of truth for both your Code and Data (for small datasets).
3. Using a dynamic `basedir` variable inside the notebook to auto-resolve file paths depending on the environment.

## Folder Structure

```text
colab-github-integration-template/
├── data/                  # Store small CSVs, JSONs, etc.
│   └── sample.csv
├── notebooks/             # Additional experimental notebooks
├── src/                   # Python scripts (models, preprocessing, etc.)
├── main.ipynb             # Entry point notebook
└── README.md              # This file
```

## How to use

1. **Clone or Use this Template**: Create your own repository using this structure.
2. **Update Placeholders in `main.ipynb`**:
   Open `main.ipynb` and update the placeholders in the first cell:
   ```python
   REPO = "YOUR_REPO_NAME"
   !git clone https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git
   ```
3. **Open in Google Colab**:
   If you have the [Open in Colab](https://chrome.google.com/webstore/detail/open-in-colab/iogfkhleblhcpcekbiedikdepphldifk) extension installed, you can simply view `main.ipynb` on GitHub and click the extension icon to instantly open it in Colab.
   
   Alternatively, go to [colab.research.google.com](https://colab.research.google.com/), select the **GitHub** tab, and paste the URL to your repository/notebook.

4. **Workflow**:
   * Set `colabrun = True` when running in Colab.
   * Colab will clone the repository, pull the latest changes, and set the dynamic `basedir`.
   * When working locally (e.g., in VS Code), set `colabrun = False`. The `basedir` will be mapped to `./`.
   * Continue to read your data or import `src` files using `os.path.join(basedir, 'data/sample.csv')`.

## Tips

* Make sure your notebooks are cleared of large outputs before committing to GitHub to prevent merge conflicts and bloated repos.
* Only commit lightweight datasets (under ~50MB) to GitHub.
* For Python dependencies, consider adding a `requirements.txt` to the root and including `!pip install -r requirements.txt` in the first cell of your notebook.