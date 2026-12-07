# ⚖️ Auto Legal Document Classifier & Risk Profiling System

An end-to-end **GenAI Legal Risk Analysis & Tracking System** built with Python, **Gemini (`gemini-4-hydrogen`)**, **Pydantic**, and **`ipywidgets`**.

Instead of generic contract summaries, this system evaluates legal agreements against **configurable company risk playbooks**, anchors every risk finding to **verbatim contract quotes**, enforces a **0–90% AI confidence cap** for human-in-the-loop governance, and exports side-by-side highlighted reports as landscape PDFs.

---

## 📸 Sample Output Preview

![Legal Risk Report Preview](reports/Contract_1_Tier-1_Commercial_Bank_page_1.png)

> 📄 [View Full Side-by-Side PDF Report](reports/Contract_1_Tier-1_Commercial_Bank.pdf)

---

## ✨ Key Features

- **Structured Schema-First Extraction:** Uses `google-genai` (`gemini-4-hydrogen`) with strict Pydantic JSON schemas for type-safe classification, metadata extraction, and risk scoring.
- **Company Risk Appetite Profiling (Legal Playbooks):** Evaluates the exact same contract against customizable corporate profiles:
  - 🏦 **Tier-1 Commercial Bank** (*Conservative* — Max Score: `30/100`)
  - 🚀 **Growth-Stage Auto FinTech** (*Balanced* — Max Score: `55/100`)
  - 💼 **High-Yield Private Credit Fund** (*Aggressive* — Max Score: `75/100`)
- **Verbatim Clause Grounding:** Extracts exact word-for-word quotes and underlines risky clauses directly inside the contract text using whitespace-tolerant regex matching.
- **AI Confidence Guardrails (0–90% Cap):** Enforces `0 <= confidence_pct <= 90` at the schema level so the system supports—rather than replaces—human legal review.
- **Interactive Split-View Dashboard:** Built with `ipywidgets` for VS Code / Jupyter, featuring a live company profile card, AI risk scorecard on the left, and an inline-highlighted document preview on the right.
- **Zero-Dependency PDF Export:** Exports the exact side-by-side dashboard view to landscape A4 PDFs via headless Microsoft Edge / Google Chrome, with optional PNG conversion via `pymupdf`.
- **Resilient API Wrapper:** Centralizes structured LLM calls with exponential backoff for transient `429`, `500`, and `503` API errors.

---

## 🏗️ Pipeline Architecture

```text
PDF Contracts (data/Contracts_30_English)
        │
        ▼  [Module 2: pypdf + pandas]
Cleaned Text DataFrame + Token Estimates
        │
        ▼  [Modules 3–5: Gemini 4 Hydrogen + Pydantic Schemas + Retry Wrapper]
Structured Risk JSON (Score 0–100 | Confidence 0–90% | Verbatim Quotes | Red Lines)
        │
        ▼  [Module 6: ipywidgets + HTML/CSS + Headless Chromium]
Interactive Split-View Analyzer  ──▶  Exportable Landscape PDF Report
```

![Flow Diagram Preview](assets/flow_diagram.jpg)
> 📄 [View Flow Diagram](assets/flow_diagram.jpg)
---

## 📂 Project Structure

```text
genai-legal-doc-classifier/
├── data/
│   └── Contracts_30_English/          # Synthetic contract dataset + low-risk control PDFs
├── reports/                           # Exported HTML, PDF, and PNG report previews
├── legal_risk_classifier_learning_guide.ipynb  # Main step-by-step learning notebook
├── .env                               # Local API key (git-ignored)
├── .gitignore
└── README.md
```

---

## 🚀 Quick Start

### 1. Clone & Create a Virtual Environment
```bash
git clone https://github.com/<your-username>/genai-legal-doc-classifier.git
cd genai-legal-doc-classifier
python -m venv .venv
```

Activate the environment:
- **Windows (PowerShell):** `.\.venv\Scripts\Activate.ps1`
- **macOS / Linux:** `source .venv/bin/activate`

### 2. Install Dependencies
```bash
pip install google-genai python-dotenv pydantic pandas pypdf pymupdf ipywidgets
```

### 3. Configure Environment Variables
Create a `.env` file in the project root:
```env
GEMINI_PREMIUM_API_KEY=your_api_key_here
```

### 4. Run the Notebook
Open `legal_risk_classifier_learning_guide.ipynb` in VS Code, select the `.venv` Python kernel, and run the cells top-to-bottom to launch the interactive analyzer.

---

## 📚 Notebook Modules

| Module | Topic | What It Covers |
| :--- | :--- | :--- |
| **Module 1** | Environment & Smoke Test | `.env` credential loading and low-token API verification |
| **Module 2** | Document Ingestion | PDF text extraction (`pypdf`), empty-file checks, and token profiling |
| **Module 3** | Structured Extraction | Reusable `call_gemini_structured()` wrapper with exponential backoff |
| **Module 4** | Clause Grounding & Guardrails | Verbatim quote underlining, `0–100` scoring, and `0–90%` confidence cap |
| **Module 5** | Company Risk Profiling | Config-driven `CompanyRiskProfile` playbooks and multi-company comparison |
| **Module 6** | Split-View UI & PDF Export | Interactive `ipywidgets` workspace and headless Chromium PDF generation |
| **Module 7** | Takeaways & Preview | Engineering lessons and sample report preview |

---

## 🛠️ Tech Stack

- **LLM & SDK:** Google GenAI SDK (`google-genai`, `gemini-4-hydrogen`)
- **Validation & Data:** `pydantic`, `pandas`, `pypdf`, `pymupdf`
- **UI & Reporting:** `ipywidgets`, HTML/CSS, Headless Edge/Chrome PDF Export

---

## ⚠️ Disclaimer

This project is built for educational and portfolio demonstration purposes using synthetic contract data. Automated risk scores and clause highlights do not constitute legal advice and must be reviewed by qualified legal counsel.