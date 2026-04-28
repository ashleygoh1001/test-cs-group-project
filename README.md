## Concordia tutorial environment

This directory contains a local checkout of the Concordia library and a small virtual environment configured so that the `concordia/examples/tutorial.ipynb` notebook runs end-to-end.

### 1. Create and activate the virtual environment

From this directory:

```bash
python3 -m venv .venv
source .venv/bin/activate
```

If the environment already exists, you only need the `source` line to activate it.

### 2. Install dependencies

With the virtual environment active:

```bash
python -m pip install --upgrade pip
cd concordia
python -m pip install -e .
cd ..
python -m pip install sentence-transformers
```

These commands install Concordia in editable mode from the local checkout plus the `sentence-transformers` package used in the tutorial.

### 3. Register the Jupyter kernel

Still with the virtual environment active:

```bash
python -m ipykernel install --user --name=thesis_testing --display-name="thesis_testing (venv)"
```

After this, select the `thesis_testing (venv)` kernel for `tutorial.ipynb` in your Jupyter environment (Cursor, VS Code, or JupyterLab).

### 4. Run the tutorial notebook

1. Open `concordia/examples/tutorial.ipynb`.
2. Make sure the kernel is set to `thesis_testing (venv)`.
3. The notebook has been configured with `DISABLE_LANGUAGE_MODEL = True`, so it will not call any external language model APIs.
4. Run all cells from top to bottom; the simulation log should render in the final cell without import errors.

# test-cs-group-project
change for PR
change for PR
