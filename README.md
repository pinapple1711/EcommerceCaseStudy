# E-Commerce Review Embeddings (Women’s Clothing Reviews)

This project analyzes customer feedback from the **Women’s Clothing E‑Commerce Reviews** dataset using **text embeddings** in Python. The main workflow lives in a Jupyter notebook and focuses on the `Review Text` column to uncover themes and sentiment-like patterns, and (optionally) store/search embeddings with **ChromaDB**.

## Project structure

```text
.
├─ README.md
└─ workspace/
   ├─ notebook.ipynb
   └─ womens_clothing_e-commerce_reviews.csv
```

## Dataset

- **File**: `workspace/womens_clothing_e-commerce_reviews.csv`
- **Key column used**: `Review Text` (free-form customer review text)

## Requirements

- **Python**: 3.10+ recommended
- **Jupyter**: to run the notebook
- **Core libraries**: `pandas`
- **Optional (vector database)**:
  - `chromadb==0.4.17`
  - `pysqlite3-binary==0.5.2` (used as a SQLite replacement in some notebook environments)

## Setup (Windows / PowerShell)

From the project root:

```bash
py -m venv .venv
.\.venv\Scripts\Activate.ps1
py -m pip install --upgrade pip
py -m pip install notebook pandas
```

If you want to use ChromaDB in the notebook:

```bash
py -m pip install chromadb==0.4.17 pysqlite3-binary==0.5.2
```

## Run

Start Jupyter and open the notebook:

```bash
jupyter notebook
```

Then open `workspace/notebook.ipynb` and run the cells top-to-bottom.

## Notes / troubleshooting

- **CSV path**: the notebook expects the CSV to be available as `womens_clothing_e-commerce_reviews.csv`. If you run the notebook from the `workspace/` folder, that path works as-is. If you run from the repository root, update the path to `workspace/womens_clothing_e-commerce_reviews.csv`.
- **ChromaDB is optional**: if you don’t need local embedding storage / similarity search, you can skip the Chroma install cell(s).
- **API keys**: if your embedding step uses an external embeddings API, set the required environment variable(s) before running the notebook (the notebook text mentions using an “embedding API service”). A common pattern is:

```bash
$env:OPENAI_API_KEY="your_key_here"
```

(Use the variable name required by your notebook/provider.)

## What you’ll get

After running the notebook you should have:

- Loaded and validated the reviews dataset
- Generated embeddings for review text
- Explored similarity / clustering / theme discovery workflows (depending on notebook cells)
- Optionally indexed embeddings in ChromaDB for fast semantic search

