# Study Materials Semantic Indexer & Topic Tree (Colab Notebook)

This repository contains a Google Colab–oriented Jupyter notebook that builds a **semantic index** and a lightweight **topic tree** from a folder of study materials (PDFs, images/scans, Word docs, text files). It also provides a **semantic search** helper to find the most relevant micro-chunks to a query.

> Notebook: `a3 (5).ipynb`

---

## What this notebook does

1. **Mounts Google Drive** so it can read a folder of source files and save an output Excel file.
2. **Installs dependencies** (Python packages and Linux tools used by OCR / PDF rendering).
3. **Extracts text** from multiple document types:
   - PDFs via `pdfminer.six`.
   - Scanned PDFs/images via **OCR** using `pdf2image` → `pytesseract` (requires Poppler).
   - DOCX via `python-docx`.
   - TXT files via plain reading.
4. **Cleans and micro-chunks** the text into small segments (default chunk size ~50 tokens/words) to improve retrieval.
5. **Embeds** all chunks using **Sentence-Transformers** model `all-mpnet-base-v2`.
6. **(Optional) Topic tree**: builds a light, hierarchical view (layers) over chunks (e.g., via clustering / size thresholds), then **exports** the resulting table to Excel.
7. **Semantic search** utility: given a text query, performs cosine similarity over embeddings and returns top-k matching chunks with source paths and scores.

---

## Key paths & outputs

- **Source folder**: `BASE_DIR = '/content/drive/MyDrive/study_materials'`
- **Exported Excel**: `OUTPUT_XLSX = '/content/drive/MyDrive/Tree_Structure.xlsx'`

The Excel contains rows where each record typically includes:
- `Path` — hierarchical path (topic layers) for the chunk.
- `Chunk Text` — the micro-chunk’s text.
- `Source File` — original file path/name.
- `Chunk Index` — chunk order/index within the file.
- `Score` — (only when searching) cosine similarity score to the query.

> Note: Column names may vary slightly depending on the specific run/cell order. The included code demonstrates saving a `pandas.DataFrame` to Excel.

---

## Dependencies

Python libraries installed by the notebook:
- `sentence-transformers`
- `pdfminer.six`
- `pytesseract`
- `python-docx`
- `openpyxl`
- `pdf2image`
- `pymupdf` (a.k.a. `fitz`)
- `numpy`, `pandas`, `scikit-learn`, `Pillow`

System packages (on Colab/Ubuntu):
- `poppler-utils` (required by `pdf2image` for PDF → image conversion)
- Tesseract OCR (preinstalled on Colab; otherwise install `tesseract-ocr`)

If running locally (not Colab), make sure:
```bash
# Ubuntu/Debian example
sudo apt-get update
sudo apt-get install -y poppler-utils tesseract-ocr
pip install -U sentence-transformers pdfminer.six pytesseract python-docx openpyxl pdf2image pymupdf pandas numpy scikit-learn pillow
