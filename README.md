# Smart Onboarding & Compliance AI Copilot

An AI-powered Streamlit application that validates scanned onboarding documents (such as Nursing Licenses and Employment Contracts) using **Azure OpenAI Vision**, cross-checks nursing licenses against a local JSON registry, tracks checklist completion, and provides a **Groq LLaMA 3** assistant with HR issue escalation logging to CSV.

---

## Project Structure

```text
AI_Hackathon/
├── main.py                      # Streamlit entry point, page config & sidebar chatbot toggle
├── requirements.txt             # Direct runtime dependencies (streamlit, python-dotenv, requests)
├── .env                         # API keys & endpoint config (gitignored; create locally)
├── .gitignore                   # Excludes venvs, .env, __pycache__, uploads, and logs
├── README.md                    # Project overview and setup instructions
├── Project_Documentation.pdf    # In-depth guide to every file, function, flow, and cleanup
├── app/
│   ├── ui.py                    # Upload workflow, progress calculation, and chatbot UI
│   ├── validator.py             # Azure OpenAI Vision HTTP client for document validation
│   ├── db_utils.py              # Nursing license JSON loader, normalizers, and DB matcher
│   ├── onboarding_checklist.py  # Required-field schemas and checklist status updater
│   ├── handlers.py              # Saves uploaded files to data/uploads/
│   ├── hr_utils.py              # Appends HR escalations to data_logs/issue_log.csv
│   └── nursing_license_db.json  # Local reference database of nursing licenses
├── data/
│   └── uploads/                 # Runtime directory for uploaded documents (gitignored)
└── data_logs/
    └── issue_log.csv            # Runtime HR escalation log (gitignored)
```

---

## Prerequisites

- **Python 3.9+**
- **Azure OpenAI** deployment with vision support (for document validation)
- **Groq API** key (for the Onboarding Copilot chatbot)

---

## Setup & Installation

1. **Create and activate a virtual environment:**

   ```powershell
   # Windows (PowerShell)
   python -m venv env
   env\Scripts\Activate.ps1
   ```

   ```bash
   # macOS / Linux
   python -m venv env
   source env/bin/activate
   ```

2. **Install dependencies:**

   ```bash
   pip install -r requirements.txt
   ```

3. **Create a `.env` file in the project root:**

   ```ini
   AZURE_OPENAI_API_KEY=your-azure-openai-key
   AZURE_OPENAI_API_BASE=https://your-resource.openai.azure.com
   AZURE_OPENAI_DEPLOYMENT_NAME=your-vision-deployment-name
   AZURE_OPENAI_API_VERSION=2024-02-15-preview
   GROQ_API_KEY=your-groq-api-key
   ```

   | Variable | Used In | Purpose |
   | --- | --- | --- |
   | `AZURE_OPENAI_API_KEY` | `app/validator.py` | Authenticates Azure OpenAI HTTP requests |
   | `AZURE_OPENAI_API_BASE` | `app/validator.py` | Base endpoint URL of the Azure OpenAI resource |
   | `AZURE_OPENAI_DEPLOYMENT_NAME` | `app/validator.py` | Name of the deployed vision-capable chat model |
   | `AZURE_OPENAI_API_VERSION` | `app/validator.py` | Azure OpenAI REST API version query parameter |
   | `GROQ_API_KEY` | `app/ui.py` | Authenticates Groq LLaMA 3 (`llama3-8b-8192`) chat requests |

4. **Run the application:**

   ```bash
   streamlit run main.py
   ```

   Streamlit opens the app at `http://localhost:8501`.

---

## How It Works

1. Upload one or more documents (`pdf`, `png`, `jpg`, `jpeg`). Files are written to `data/uploads/` by `app/handlers.py`.
2. Click **Validate Documents**. Each file is base64-encoded and sent to Azure OpenAI Vision via `app/validator.py`.
3. If the detected document type is `Nursing License`, `app/db_utils.py` compares the extracted fields against `app/nursing_license_db.json` and records a `database_check` result.
4. `app/onboarding_checklist.py` updates checklist statuses and `app/ui.py` calculates overall completion (counting a document only when all required fields pass).
5. Open **Chatbot Assistant** in the sidebar to ask about validation failures. If you ask to escalate to HR and provide your name and issue description, the bot emits a JSON block that `app/ui.py` parses and logs via `app/hr_utils.py` to `data_logs/issue_log.csv`.

---

## Documentation

See `Project_Documentation.pdf` in the repository root for a complete, line-by-line architectural and functional breakdown of every file, function, data schema, edge case, and the dead-code cleanup performed on the project.
