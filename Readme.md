<div align="center">

<img src="assets/banner.svg" alt="Financial Doc Agent" width="100%"/>

</div>

<div align="center">

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)
![Gemini](https://img.shields.io/badge/Gemini-2.5_Flash-4285F4?style=for-the-badge&logo=googlegemini&logoColor=white)

**Upload an invoice, receipt, statement or spreadsheet. Get its type, a summary and extracted fields back.**

</div>

## What it does

- **OCR**: extracts text from PDFs (PyMuPDF) and images (Tesseract).
- **Classification**: keyword-scored labels: Invoice, Receipt, Purchase Order, Bank Statement, Tax Document, Salary Slip, Financial Report, or Unknown, with a confidence score.
- **Gemini analysis**: summarizes the document and extracts entities with Gemini 2.5 Flash.
- **Tabular insights**: CSV and Excel files are previewed and analyzed by Gemini.
- **Streamlit UI**: multi-file upload on top of the FastAPI backend.

## Pipeline

```mermaid
flowchart LR
    U[Streamlit UI] -->|POST /analyze/| A[FastAPI]
    A --> T{File type}
    T -->|PDF / image| O[OCR: PyMuPDF + Tesseract]
    O --> C[Keyword classifier]
    C --> G[Gemini 2.5 Flash]
    T -->|CSV / XLSX| P[pandas preview]
    P --> G
    G --> R[Reasoning + metrics]
    R --> U
```

## Quick start

Requires Python 3.10+ and the Tesseract binary for image OCR.

```bash
git clone https://github.com/yash249114/financial_doc_agent.git
cd financial_doc_agent
python -m venv venv && source venv/bin/activate     # Windows: venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env                                # set GEMINI_API_KEY
python run_project.py
```

`run_project.py` starts `uvicorn api.main:app --reload` and `streamlit run ui/app.py` together.

## Layout

```text
api/
├── main.py                  FastAPI app
├── routes/document.py       POST /analyze/
├── services/                ocr, classification, gemini, reasoning
├── models/schemas.py
└── config.py, utils/logger.py
ui/app.py                    Streamlit front end
run_project.py               launches backend and UI
batch_processor.py           legacy batch script (see limitations)
```

## Limitations

- Classification is keyword matching, not a trained model.
- `batch_processor.py` is a legacy script that imports modules (`ocr_agent`, `classify_agent`, and others) that are not in this repo; use the API instead.
- No automated tests and no license file yet.
