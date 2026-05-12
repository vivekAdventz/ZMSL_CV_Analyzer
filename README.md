# ZMSL CV Analyzer

A Flask web app that extracts structured candidate data from CV text using Google Gemini, ranks candidates against a job description with embeddings and FAISS, and scores top matches with generative justification. The UI supports bulk folder upload (PDF and Word), a recruitment dashboard, and Excel export.

## Requirements

- Python 3.10+ recommended
- A [Google AI Studio](https://aistudio.google.com/) API key with access to Gemini models used by the app (`gemini-2.5-pro` and `gemini-embedding-2`)

## Setup

1. Clone the repository and create a virtual environment (optional but recommended):

   ```powershell
   python -m venv .venv
   .\.venv\Scripts\Activate.ps1
   ```

2. Install dependencies:

   ```powershell
   pip install -r requirements.txt
   ```

3. Create a `.env` file in the project root (this file is gitignored):

   ```env
   GOOGLE_API_KEY=your_api_key_here
   ```

## Run

```powershell
python main.py
```

The server listens on **http://0.0.0.0:5136** with Flask debug enabled. Open **http://127.0.0.1:5136** in your browser.

## How it works

1. **CV analysis** — Paste or ingest CV text; Gemini returns JSON fields such as name, contact, experience, skills, summary, and education.
2. **Job matching** — The job description and candidate summaries/skills are embedded; FAISS finds the nearest candidates in embedding space; Gemini then assigns a 0–100 score and a short justification for the top matches.

## HTTP API

All JSON APIs expect `Content-Type: application/json`.

### `POST /api/analyze-cv`

Analyzes a single CV body.

**Body:**

```json
{
  "cvText": "Plain text of the resume (minimum ~50 characters)."
}
```

**Success:** JSON object with extracted candidate fields (structure defined by the model prompt in `main.py`).

**Errors:** `400` if text is missing or too short; `500` if the model response is not valid JSON.

### `POST /api/compare`

Scores candidates against a job description.

**Body:**

```json
{
  "jdText": "Full job description text.",
  "candidates": [
    {
      "name": "...",
      "totalExperienceYears": 0,
      "summary": "...",
      "skills": ["skill1", "skill2"]
    }
  ]
}
```

**Success:** JSON array of objects with `name`, `score` (0–100), and `justification`, sorted by score descending (up to three top matches are enriched with AI justification).

**Errors:** `400` if the job description or candidates are missing.

## Project layout

| Path | Role |
|------|------|
| `main.py` | Flask app, Gemini integration, FAISS ranking |
| `templates/index.html` | Web UI |
| `static/` | Client scripts and styles |

## Security notes

- Never commit `.env` or real API keys.
- Running with `debug=True` is convenient for development only; use a production WSGI server and disable debug for deployment.
