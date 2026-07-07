# TaxFiler AI Assistant

TaxFiler AI Assistant is a full-stack AI tax analysis application for Indian taxpayers. It extracts text from uploaded financial documents with OCR, sends the extracted context to Gemini, and returns a structured tax summary, risk dashboard, and conversational follow-up support.

## Features

- Upload tax documents such as Form 16, Form 26AS, salary slips, and bank statements.
- Extract document text with OCR using Tesseract and Pillow.
- Generate AI-assisted tax summaries, ITR form suggestions, tax liability estimates, and deduction insights.
- Continue the conversation with an AI tax consultant after the initial report.
- Add extra documents to an ongoing session for richer tax context.
- Client-side signup and login flow for demo access.
- Markdown-rendered AI responses with tables and formatted analysis.

## Technologies Used

- **Frontend:** Next.js 14, React 18, TypeScript, Tailwind CSS, Framer Motion
- **Backend:** FastAPI, Uvicorn, Python
- **AI:** Google Gemini API
- **OCR:** Tesseract OCR, pytesseract, Pillow
- **Formatting:** React Markdown, remark-gfm

## Project Architecture

```text
Browser / Next.js UI
        |
        | REST requests
        v
FastAPI backend
        |
        | OCR extraction
        v
Tesseract + Pillow
        |
        | extracted document text
        v
Gemini tax analysis and chat
```

The frontend handles document upload, onboarding, authentication demo state, and AI report rendering. The backend exposes OCR, analysis, upload, chat, and health endpoints, keeps lightweight in-memory session context, and integrates with Gemini through an environment-provided API key.

## Installation

### Prerequisites

- Node.js 18 or newer
- Python 3.10 or newer
- Tesseract OCR installed and available on your system PATH
- A Google Gemini API key

### Backend Setup

```bash
cd backend
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
copy .env.example .env
```

Update `backend/.env` with your Gemini API key:

```env
GEMINI_API_KEY=your_gemini_api_key_here
ALLOWED_ORIGINS=http://localhost:3000
```

Start the API:

```bash
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

### Frontend Setup

```bash
cd frontend
npm install
copy .env.example .env.local
npm run dev
```

The app runs at `http://localhost:3000` and expects the backend at `http://localhost:8000` by default.

## Usage

1. Open the frontend in your browser.
2. Create a demo account or log in with locally saved credentials.
3. Complete the tax profile form.
4. Upload a financial document image or PDF.
5. Review the extracted text and run AI analysis.
6. Ask follow-up tax questions or upload additional documents in the chat.

## Screenshots

> Screenshots can be added after running the application locally.

| Home | Tax Analysis | AI Chat |
|------|--------------|---------|
| `docs/screenshots/home.png` | `docs/screenshots/analysis.png` | `docs/screenshots/chat.png` |

## Folder Structure

```text
taxfiler-starter/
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
└── README.md
```

## Future Improvements

- Replace demo localStorage authentication with secure backend authentication.
- Add persistent database-backed user sessions and tax report history.
- Support direct PDF text extraction in addition to OCR-based image parsing.
- Add automated tests for FastAPI endpoints and frontend workflows.
- Deploy the frontend and API with production-grade environment management.
- Add downloadable PDF reports for generated tax summaries.

## License

This project is available under the MIT License.
