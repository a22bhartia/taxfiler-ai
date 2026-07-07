# TaxFiler AI Assistant

<div align="center">

[![License](https://img.shields.io/badge/License-MIT-blue.svg?style=for-the-badge)](LICENSE)
[![GitHub Workflow Status](https://img.shields.io/github/actions/workflow/status/a22bhartia/taxfiler-ai/ci.yml?branch=main&style=for-the-badge)](https://github.com/a22bhartia/taxfiler-ai/actions)
[![Next.js](https://img.shields.io/badge/Next.js-14.2.10-black?style=for-the-badge&logo=next.js)](https://nextjs.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-v0.100+-009688?style=for-the-badge&logo=fastapi)](https://fastapi.tiangolo.com/)
[![Gemini API](https://img.shields.io/badge/Google_Gemini-2.5_Pro-blueviolet?style=for-the-badge&logo=google)](https://ai.google.dev/)

**An intelligent, full-stack AI tax analysis and advisory application designed specifically for Indian taxpayers.**

[Key Features](#-key-features) • [System Architecture](#%EF%B8%8F-system-architecture) • [Getting Started](#-getting-started) • [API Schema](#-api-endpoints) • [Contributing](#-contributing)

</div>

---

## 📖 Project Overview

TaxFiler AI Assistant simplifies tax compliance and optimization by automating document parsing, analysis, and advisory using cutting-edge OCR and Large Language Models. 

Users can upload complex financial document scans (like Form 16, Form 26AS, salary slips, and investment proofs) and receive:
1. **Instant OCR Text Extraction** via pytesseract.
2. **Comprehensive Tax Report Generation** containing salary summaries, deduction assessments, computed gross vs. taxable income, and estimated tax liabilities.
3. **Automated ITR Form Suggestions** (ITR-1, ITR-2, etc.) mapped directly to user profiles.
4. **Interactive Tax Health & Risk Dashboard** predicting notice risk, compliance ratings, and missing deduction utilization (80C, 80D, 80TTA).
5. **A Persistent Conversational Chat Interface** acting as a digital Chartered Accountant (CA) to answer subsequent questions based on the analyzed documents.

---

## 🚀 Key Features

* **📷 Multipage OCR Processing:** Seamlessly processes document image files using Python's Pillow library and Tesseract OCR engine.
* **🧠 Gemini Pro-Powered Analysis:** Leverages Google's Gemini 2.5 Pro to conduct context-aware Indian tax parsing, compliance checks, and deductions mapping.
* **💬 Conversational Context Continuity:** In-memory session management in FastAPI retains conversational history and cumulative document context for direct, relative tax Q&A.
* **📊 Tax Risk Dashboard:** A beautifully formatted UI dashboard showing notice risk levels, compliance health scores, and recommended actions.
* **🔐 Secure Environment Configuration:** Decoupled secrets management via `.env` configuration for both client and API server layers.
* **🎨 Modern UI/UX:** Responsive Next.js interface stylized with Tailwind CSS and Framer Motion micro-animations.

---

## 🛠️ System Architecture

The following diagram illustrates the flow of user data, OCR processing, and Gemini-based reasoning:

```mermaid
graph TD
    %% User Interfaces & Actions
    A[Browser Client / Next.js] -->|1. Upload Document Image| B(FastAPI API Server)
    A -->|4. Ask Follow-up Questions / Add Context| B
    
    %% Processing Pipeline
    subgraph Backend OCR & Parsing
        B -->|2. Feed Image Stream| C[Pillow & Tesseract OCR Engine]
        C -->|3. Return Extracted Text Content| B
    end

    %% AI Model Integration
    subgraph AI Advisory & LLM Reasoning
        B -->|4a. Build Rich CA Persona Prompt| D[Gemini 2.5 Pro Model]
        B -->|4b. Query with Chat Context History| D
        D -->|5. Return Markdown Tax Analysis / Answers| B
    end
    
    %% Return to Client
    B -->|6. Render Rich Report & Conversation| A
```

---

## ⚙️ Getting Started

### Prerequisites
Make sure you have the following installed on your machine:
* **Node.js** 18 or newer
* **Python** 3.10 or newer
* **Tesseract OCR Engine** installed and added to your system environment variables (`PATH`).
* **Google Gemini API Key** (Get one from [Google AI Studio](https://aistudio.google.com/)).

---

### 📂 Folder Structure

```text
taxfiler-starter/
├── .github/
│   ├── ISSUE_TEMPLATE/
│   │   ├── bug_report.md
│   │   └── feature_request.md
│   └── workflows/
│       └── ci.yml
├── backend/
│   ├── app/
│   │   └── main.py
│   ├── .env.example
│   └── requirements.txt
├── frontend/
│   ├── app/
│   │   ├── login/
│   │   ├── signup/
│   │   ├── styles/
│   │   ├── taxfiler/
│   │   ├── layout.tsx
│   │   └── page.tsx
│   ├── .env.example
│   ├── package.json
│   ├── tailwind.config.js
│   └── tsconfig.json
├── .gitignore
├── LICENSE
├── CONTRIBUTING.md
└── README.md
```

---

### 📥 Installation & Setup

#### 1. Clone the Repository
```bash
git clone https://github.com/a22bhartia/taxfiler-ai.git
cd taxfiler-ai
```

#### 2. Backend API Setup
1. Navigate to the backend directory:
   ```bash
   cd backend
   ```
2. Create and activate a Python virtual environment:
   ```bash
   python -m venv .venv
   # Windows:
   .venv\Scripts\activate
   # macOS/Linux:
   source .venv/bin/activate
   ```
3. Install required libraries:
   ```bash
   pip install -r requirements.txt
   ```
4. Configure environment variables:
   ```bash
   copy .env.example .env
   ```
   Open `.env` and fill in your Gemini API Key:
   ```env
   GEMINI_API_KEY=your_gemini_api_key_here
   ALLOWED_ORIGINS=http://localhost:3000,http://127.0.0.1:3000
   ```
5. Run the FastAPI development server:
   ```bash
   uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
   ```

#### 3. Frontend Next.js Setup
1. In a new terminal, navigate to the frontend directory:
   ```bash
   cd frontend
   ```
2. Install npm dependencies:
   ```bash
   npm install
   ```
3. Setup the frontend configuration:
   ```bash
   copy .env.example .env.local
   ```
4. Run the Next.js local server:
   ```bash
   npm run dev
   ```
5. Open your browser and navigate to `http://localhost:3000`.

---

## ⚡ API Endpoints

The backend server runs locally on `http://localhost:8000` by default and exposes the following endpoints:

| Endpoint | Method | Description | Payload Schema |
|---|---|---|---|
| `/healthz` | `GET` | Health check endpoint returning API service availability. | None |
| `/extract-text` | `POST` | Primary OCR text extraction route for standalone verification. | `Multipart/Form-Data` (file) |
| `/upload-doc` | `POST` | Upload and append new document context to a user's running session. | `Multipart/Form-Data` (user_id, file) |
| `/analyze-text` | `POST` | Core CA advisory engine compiling context and returning full report. | `JSON` `{ text: string, user_id: string }` |
| `/chat` | `POST` | Session-backed conversational chatbot endpoint. | `JSON` `{ user_id: string, message: string }` |

---

## 🔮 Future Enhancements (Resume Backlog)

- [ ] **Secure Database Persistence:** Transition from in-memory session arrays to MongoDB or PostgreSQL for user profiles and multi-year tax reports.
- [ ] **Robust Auth (JWT):** Implement NextAuth/Auth.js on the frontend paired with backend token validation instead of local state storage.
- [ ] **Direct PDF/Digital Report Parsing:** Integrate Python libraries (e.g. `PyPDF2` or `pdfplumber`) to extract structured text directly from native digital PDF sheets without OCR noise.
- [ ] **Docker Containers:** Add multi-container Dockerfiles for frontend, backend, and redis services to orchestrate containerized development and deployment.

---

## 📜 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
