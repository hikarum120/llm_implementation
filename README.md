can# Excel Formula Evaluator (LLM-assisted)

This repository contains a small Jupyter notebook that extracts formulas from an Excel file and uses a large language model to explain and evaluate whether each formula aligns with nearby descriptions/labels.

**Highlights**
- Extract formulas from Excel cells using `openpyxl`.
- Build a JSON representation of cells and formula flags.
- Send structured prompts to an LLM to generate plain-language explanations and an "alignment" check versus cell descriptions.
- Write results to `./output/result.json` for review.

**Files**
- [extract_formula.ipynb](extract_formula.ipynb) — main notebook demonstrating extraction, LLM prompt templates, and result export.

**Requirements**
- Python 3.8+.
- Dependencies (examples): `openpyxl`, `python-dotenv`, `openai` (or your preferred SDK), `pydantic`.

Install dependencies (example):

```bash
pip install openpyxl python-dotenv openai pydantic
```

**Configuration**
- Put your LLM API key in an environment variable used by the notebook. The notebook expects `GROQ_API_KEY` (used when constructing the `OpenAI` client with a Groq-compatible base URL). If you use a different provider or variable name, update the notebook accordingly.

**Usage**
1. Place the Excel workbook next to the notebook. The notebook currently loads `./extraxt_formula.xlsx` (note the filename in the notebook — rename your file or update the path). Ensure the workbook has the cells/labels you want to evaluate.
2. Open [extract_formula.ipynb](extract_formula.ipynb) in Jupyter and run the cells top-to-bottom.
3. After the LLM step, the notebook writes structured results to `./output/result.json`.

**How it works (quick overview)**
- The notebook uses `openpyxl.load_workbook(..., data_only=False)` to retrieve formula text rather than computed results.
- It iterates a configurable range of rows/columns to build a dictionary describing each cell, whether it contains a formula, and the text/value.
- A system prompt template defines how the model should evaluate formulas, locate context labels (above/left), and return a structured response.
- The notebook demonstrates calling an LLM client and parsing the JSON-like structured output into Pydantic models before saving.

**Output**
- Results are saved to `./output/result.json` containing a list of analyzed cells with fields such as `cell_id`, `value`, `explanation`, `alighment` (boolean), and `comment`.

**Notes & TODOs**
- The notebook contains a few typos in variable names and example filenames (e.g., `extraxt_formula.xlsx`, `alighment`). You may want to correct those when adapting the notebook into a standalone script.
- Choose your preferred LLM client and model; the notebook shows an example using a Groq-compatible `OpenAI` client.


