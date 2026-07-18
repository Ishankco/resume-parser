# Resume Parser

Python-based resume parser that uses NLP to extract structured candidate data from uploaded resumes and append rows to a master Excel sheet.

## Features (planned)

- Upload PDF/DOCX resumes
- Extract: name, email, location, phone, skills, work experience, companies, projects
- Automatically append parsed data to `data/master.xlsx`

## Tech Stack

- Python 3.10+
- spaCy (NLP)
- pdfplumber / python-docx (document reading)
- openpyxl (Excel writing)
- Streamlit (upload UI)

## Setup

```bash
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
python -m spacy download en_core_web_sm
streamlit run src/app.py
```

## Project Structure

```
resume-parser/
├── data/
│   ├── uploads/
│   └── master.xlsx
├── src/
│   ├── parser.py
│   ├── excel_writer.py
│   └── app.py
├── requirements.txt
└── README.md
```
