# ConnectR — UDAYA

A Django-based study-notes platform with AI-powered summarization and a context-aware chatbot.

## Overview
- Upload, tag, view, download, and rate study notes (PDF, DOCX, PPTX, TXT).
- Auto-generate tags and summaries using local NLP (KeyBERT/RAKE) and optional cloud AI (Gemini/OpenAI).
- Ask questions grounded in an uploaded note via `AIService`.

## Features
- User registration/login and profile images.
- Note upload with file-text extraction (PyPDF2, pdfminer, OCR fallback via Tesseract).
- Auto-tagging (KeyBERT + RAKE + frequency heuristics).
- AI summary generation and a chat endpoint backed by Gemini/OpenAI.
- Explore notes with filters (semester, subject, tags, uploader).

## Important files
- Project entry: [manage.py](manage.py)
- Settings: [connectR/settings.py](connectR/settings.py)
- Models: [core/models.py](core/models.py)
- Views & forms: [core/views.py](core/views.py)
- AI service: [core/services/ai_services.py](core/services/ai_services.py)
- URL routing: [core/urls.py](core/urls.py)
- Templates: [templates/base.html](templates/base.html), [templates/core/](templates/core/)

## Requirements
See `requirements.txt` for Python dependencies. Additional native tools required for full functionality:
- poppler-utils (for `pdf2image` / `convert_from_path`)
- tesseract-ocr (for OCR via `pytesseract`)
- A system with sufficient memory for optional NLP models (KeyBERT, sentence-transformers)

On Debian/Ubuntu:
```bash
sudo apt update
sudo apt install -y poppler-utils tesseract-ocr libmagic1
```

## Environment variables (.env)
Create a `.env` in the project root with at least the following keys:
```
EMAIL_HOST_USER=you@example.com
EMAIL_HOST_PASSWORD=your-email-password
GEMINI_API_KEY=your-gemini-key   # optional if using Gemini
OPENAI_API_KEY=your-openai-key   # optional if using OpenAI
# Optional system helpers:
POPPLER_PATH=/usr/bin   # if pdf2image needs explicit poppler path
TESSERACT_CMD=/usr/bin/tesseract  # if tesseract is not on PATH
```

## Quick start (development)
```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
# create .env with the keys above
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```
Open `http://127.0.0.1:8000/` in your browser.

## AI features & costs
- The `AIService` in [core/services/ai_services.py](core/services/ai_services.py) uploads PDFs to the Gemini File API and uses a chat model to answer questions. Ensure `GEMINI_API_KEY` is set and be mindful of API usage and costs.
- If you don't set API keys, the site still works for uploads, tagging (local NLP), and browsing; AI calls will fail with descriptive errors.

## File processing behavior
- PDFs first use `PyPDF2` and `pdfminer` for text extraction; when text is not found, the code falls back to OCR with `pdf2image` + `pytesseract` for scanned PDFs.
- DOCX and PPTX are parsed with `docx2txt` and `python-pptx` respectively.
- Tags are created from combined sources (KeyBERT, RAKE, frequency heuristics).

## Troubleshooting
- Missing NLTK corpora: the app tries to download required NLTK data at runtime; for offline installs, download `punkt` and `stopwords` ahead of time.
- If `pdf2image` fails, set `POPPLER_PATH` in `.env` to your poppler installation.
- If uploads to Gemini fail, check `GEMINI_API_KEY` and network access; see logs printed by `AIService`.

## Tests
- There are no dedicated tests added; add Django tests under `core/tests.py` and run with:
```bash
python manage.py test
```

## Contributing
- Open an issue or PR. Follow Django app patterns and add tests for new behavior.

## License
- Add your preferred license information here.

---
If you want, I can: add a short CONTRIBUTING.md, add example `.env`, or tailor the README with deployment steps (Docker/Gunicorn + Nginx).