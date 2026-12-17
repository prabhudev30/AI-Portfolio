# AI Coding & Document Extraction Agent

Python and Streamlit application for document extraction, invoice processing and optional Groq AI assistance.

**Live Demo:** https://ai-coding-agent-bc4pwsnyiwimg48kf4rtu2.streamlit.app/

## 1. Overview
Extracts supported technical and business documents into Markdown reports.

## 2. Objectives
- Document extraction
- Invoice validation
- Individual and batch processing
- Optional AI assistance

## 3. Technology
Python, Streamlit, Groq, pypdf, python-docx, python-dotenv and pytest.

## 4. Features
- PDF, DOCX, TXT, Markdown, EML and source-code extraction
- Invoice validation and Markdown reports
- Batch processing and CSV export

## 5. Workflow
Upload files, select a workflow, process, review and export results.

## 6. Architecture
Application: app.py. Modules: src/. Automated tests: tests/. Sample files: sample_data/.

## 7. Invoice Validation
Validates customer name, invoice number, invoice date, due date and positive invoice total.

## 8. Sample Data
Includes five fictional customer datasets.

## 9. Screenshots
![Invoice Processing](./fb8ca7e3-6024-4cd1-88e1-d2bfecf7eca4.jpg)

![Extraction Logs](./57f8a0fd-7e28-43a5-8551-efb25c36c5f6.jpg)

## 10. Installation
Python 3.11 or newer. Install dependencies with: python -m pip install -r requirements.txt

## 11. Security
Keep API keys private. Never publish .env. Uploaded source code is not executed.

## 12. Testing
Original source: 15 tests passed and Python compile check passed on 17 December 2026. Portfolio copy still requires verification.

## 13. Deployment
Streamlit Community Cloud: https://ai-coding-agent-bc4pwsnyiwimg48kf4rtu2.streamlit.app/

## 14. Limitations
Scanned PDFs may require OCR. AI responses require human review. OCR and expanded edge-case testing are potential improvements.

## Learning Outcomes
Python, modular design, document extraction, invoice validation, testing and deployment.

## Author
B. Prabhudev | B.E. ECE | Sathyabama Institute of Science and Technology
T.I.M.E. Generative AI Programme — Batch TI10
GitHub: https://github.com/prabhudev30
