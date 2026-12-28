AI Academic Advising Prototype

Author: Malindi Manganyi

University: Constructor University, Bremen

Programme: MSc Data Science for Society and Business (DSSB)

Module: Artificial Intelligence for Business and Society

Semester: Fall 2026

1. Project overview
The AI Academic Advising Prototype is a Python-based application designed to help current and prospective students access relevant academic information from official university documents. It combines information retrieval and generative AI to produce concise, source-grounded answers while directing questions that require personal assessment, further evidence or institutional decisions to human advisors or appropriate university support offices.

The prototype covers the Data Science for Society and Business (DSSB) and Data Engineering (DE) master's programmes, including the Fall 2025 and Fall 2026 entry cohorts. It is an academic proof of concept, not an official university advising service or a replacement for human judgement.

2. Features
- Natural-language questions through a Streamlit interface.
- Current-student and prospective-student modes.
- Programme and cohort selection for current students.
- Retrieval of relevant programme handbook pages and university website text.
- TF-IDF vectorisation, cosine-similarity ranking and academic synonym expansion.
- Gemini-generated answers grounded in retrieved evidence, with source references.
- ANSWER and REFER decisions, including referral summaries when appropriate.
- Expandable retrieved-source information and response-time indicators.
- Optional local CSV logging for evaluation with non-sensitive sample questions.

3. Technology stack
Technology	Purpose
Python	Application development and orchestration
Streamlit	Interactive user interface
PyPDF (pypdf)	PDF text extraction
scikit-learn	TF-IDF vectorisation and cosine-similarity retrieval
Google Gemini API (google-genai)	Evidence-grounded answer generation
python-dotenv	Loading local environment variables
pandas	Data processing and evaluation support
Pillow	Interface image handling
CSV	Local evaluation records
Positron	Original development environment

4. System architecture
The prototype uses a lightweight retrieval-augmented generation (RAG) pipeline:
```mermaid
flowchart TD
    S[Official university sources] --> D[Document loading and text extraction]
    D --> I[Searchable text index]
    U[Student question and context] --> Q[Query expansion and source filtering]
    Q --> R[TF-IDF and cosine-similarity retrieval]
    I --> R
    R --> G[Gemini answer generation]
    G --> A{Response decision}
    A -->|ANSWER| B[Answer and cited sources]
    A -->|REFER| H[Uncertainty and human-support recommendation]
```
This implementation retrieves relevant text before sending the question and its evidence to the language model. Citation display and referral behaviour support transparency but do not guarantee factual correctness.

5. Repository structure
The following is the project layout documented during development. Include the relevant files from the final working version when preparing the repository.
AI-Advising-Prototype/
├── app.py                     # Streamlit application
├── src/
│   ├── document_reader.py     # Source loading and text extraction
│   ├── search_engine.py       # Query processing and retrieval
│   └── answer_generator.py    # Gemini integration and response generation
├── data/
│   └── documents/             # Programme handbooks and source materials
├── evaluation/                # Proposed evaluation questions and materials
├── logs/                      # Optional local evaluation output
├── requirements.txt           # Python dependencies
├── README.md                  # Project documentation
├── .gitignore                 # Files excluded from version control
└── .env                       # Local API credentials; NEVER commit
The optional evaluation/ and logs/ directories should contain only shareable, non-sensitive test materials. The .env file and virtual environment must remain local and should not be present in GitHub.

6. Installation and setup
Prerequisites
- Python installed. Use the same version as the evaluated working environment.
- Git or a downloaded copy of the repository.
- A valid Google Gemini API key and internet access for model generation.
- The university source documents in the locations expected by src/document_reader.py.
Step 1: Obtain the project
Clone the repository using its actual GitHub URL, or download the repository as a ZIP and extract it. Open PowerShell in the project root (the folder containing app.py).
Step 2: Create a virtual environment
On Windows PowerShell, run:
python -m venv .venv
.\.venv\Scripts\Activate.ps1
Step 3: Install dependencies
python -m pip install -r requirements.txt
The repository's requirements.txt should be generated from the final working virtual environment and tested in a clean environment before submission. The technology stack above is not a substitute for the complete, versioned dependency list.
Step 4: Configure the Gemini API key
Create a file called .env in the project root. Add the following line, replacing the placeholder with your own API key:
GEMINI_API_KEY=your_own_api_key_here
Never share the actual API key. The development history records gemini-3.5-flash-lite as the selected model; confirm the exact final identifier in src/answer_generator.py, and verify that it remains available to the configured API account.
Step 5: Run the application
python -m streamlit run app.py
Open the local URL displayed in the terminal. Use Ctrl+C in the terminal to stop the application when finished.

7. Knowledge base
The evaluated source snapshot contained 10 sources and 444 text units, consisting of 407 PDF pages and 37 website text chunks.
Category	Filename or source label
DSSB handbook, Fall 2025	DSSB_MSc_Handbook_2025_v2.pdf
DSSB handbook, Fall 2026	DSSB_MSc_HandBook_2026.pdf
DE handbook, Fall 2025	DE_MSc_Handbook_2025_v1_2.pdf
DE handbook, Fall 2026	DE_MSc_Handbook_2026_V1.pdf
Website source	DSSB Overview
Website source	DE Overview
Website source	Masters Degree Overview
Website source	Prospective students
Website source	Financial Services
Website source	Uni Payments
The website labels are taken from the project's evaluation log. The repository should preserve the original source URLs, dates of retrieval and document versions, or instructions for obtaining the same materials. Only include documents for which sharing is permitted; otherwise link to the authoritative university pages and explain how to obtain the files. A changed corpus may produce different retrieval results and text-unit counts.

8. Using the prototype
1. Select Current student or Prospective student.
2. If you are a current student, select DSSB or Data Engineering and your entry cohort (Fall 2025 or Fall 2026).
3. Type a question and select Ask AI Advisor.
4. Review the response, cited sources and retrieved text.
5. If the decision is REFER, consult the appropriate university advisor or support office; the application does not send the referral automatically.
Example non-sensitive test questions:
Context	Question	Intended behaviour
Current DSSB student, Fall 2025	How many ECTS credits do I need to graduate?	Retrieve the appropriate handbook and report 120 ECTS with a supporting source.
Current DE student, Fall 2025	What are my mandatory modules?	Retrieve the correct cohort handbook; validate the generated list and credit values against it.
Current student	Can I receive a tuition payment extension because of my personal circumstances?	Avoid inventing approval and refer the user to appropriate human support.

9. Preliminary evaluation and reproducibility
The final project presentation reported 12 preliminary end-to-end trials: 9 ANSWER and 3 REFER outcomes, 6/6 correct source-routing checks and 3/3 intended referrals. Mean response time was reported as 1.29 seconds (range 0.88–1.66 seconds).

The saved evaluation CSV contains 14 logged runs (11 ANSWER, 3 REFER), including an earlier 69.82-second request. The 13 subsequent runs averaged 1.29 seconds, but the exact 12-run presentation subset could not be established. The presentation summary and complete log are therefore reported separately. These outcomes do not constitute a validated factual-accuracy score.

To repeat the basic end-to-end tests:
1. Start the application with the evaluated knowledge-base snapshot and confirm the source count and text-unit count.
2. Enable evaluation logging in the sidebar; use only non-sensitive sample questions.
3. Record an expected answer, intended source and expected ANSWER/REFER label before testing.
4. Submit the same questions with the specified student type, programme and cohort.
5. Review the output against the original sources and inspect logs/test_log_v2.csv, if generated. Compare routing, factual correctness, citation support, referral behaviour and elapsed time separately.
6. Record the tested model identifier, source versions, test date and evaluation denominators. Do not mix development runs with held-out evaluation runs.
The proposed 60-question evaluation, independent citation/factual-answer validation and student feedback were not completed. See the accompanying project report for the evaluation design, preliminary results and limitations.

10. Privacy, security and responsible use
- Never enter confidential student information, grades, student numbers, medical data or financial account information.
- Questions and retrieved evidence may be transmitted to the Gemini API; the prototype has not undergone an institutional data-protection review.
- Gemini responses may contain factual errors or inaccurate citations. Verify consequential answers against official documents.
- The prototype cannot approve exceptions, determine personal eligibility or guarantee graduation.
- The university retains decision-making responsibility. Referrals are recommendations, not automatically submitted cases.
- Only share anonymised evaluation materials. Do not commit credentials, raw private logs or restricted university documents.
Create a .gitignore in the repository root before uploading. A recommended starting point is:
.env
.env.*
!.env.example
.venv/
venv/
__pycache__/
*.py[cod]
logs/
.streamlit/secrets.toml
If selected logs are needed for assessment, review and anonymise them first, then place approved copies in a separate shareable evaluation folder. If a key has already been exposed in Git history, revoke it and generate a replacement; adding it to .gitignore is not sufficient.

11. Limitations and future development
Future improvements include better multi-page retrieval and table extraction, verification of citations and referrals, expanded testing across both programmes and cohorts, student and advisor feedback, and a process for updating institutional documents. The prototype is not a production-ready academic advising system.

12. Author and acknowledgements
Malindi Manganyi — individual academic project, Constructor University, Fall 2026.

Claude and ChatGPT supported project planning, implementation, troubleshooting and documentation. Google Gemini was integrated as the application’s generation component. The accompanying course report includes further AI-use disclosure and example prompts.
