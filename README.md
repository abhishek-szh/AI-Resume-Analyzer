# AI Resume Analyzer

Upload a text-based PDF and paste a job description to see a match score, shared skills, missing skills and suggestions.

## Run locally

From the repository root, activate a Python virtual environment. The current requirements file includes Streamlit and omits packages used by the FastAPI server. Install the runtime dependencies directly.

~~~sh
python -m pip install fastapi uvicorn python-multipart pypdf scikit-learn
python -m uvicorn backend.app:app --host 127.0.0.1 --port 8123
~~~

In another terminal at the repository root, start the browser interface.

~~~sh
python -m http.server 8000 --bind 127.0.0.1 --directory frontend
~~~

Open [the analyzer](http://127.0.0.1:8000) or [the API docs](http://127.0.0.1:8123/docs). The [frontend](frontend/script.js) sends a multipart request to `POST /analyze` with fields `resume` and `job_description`. Keep port 8123 free for the API.

## How to interpret the score

The [scoring code](backend/src/resume_analyzer.py) combines two percentages.

- **60% text similarity** comes from cosine similarity between TF-IDF vectors.
- **40% skill coverage** comes from the fraction of recognized job skills also present in the resume. If the job contains no recognized skills, this component is zero.

For example, 70% similarity and 50% coverage give a score of 62. The skill list is fixed, so it can miss synonyms. The [PDF reader](backend/src/pdf_parser.py) extracts embedded text and does not perform OCR. Image-only scans may produce poor results. Treat the score as a prompt for reviewing the wording.
