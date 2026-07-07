# Contributing to TaxFiler AI Assistant

Thank you for your interest in contributing to TaxFiler AI Assistant! We welcome contributions from developers of all skill levels to help make tax filing simpler and smarter for everyone.

Please read through this guide to understand our development workflows and guidelines.

---

## 🛠️ Getting Started

### 1. Fork & Clone
1. Fork the repository on GitHub.
2. Clone your fork locally:
   ```bash
   git clone https://github.com/YOUR_USERNAME/taxfiler-ai.git
   cd taxfiler-ai
   ```

### 2. Project Architecture
The repository is split into two main directories:
- `/backend`: FastAPI service (Python 3.10+) utilizing Gemini Pro and Tesseract OCR.
- `/frontend`: Next.js (TypeScript, Tailwind CSS, Framer Motion) client interface.

Refer to the root [README.md](README.md) for individual setup instructions for both frontend and backend.

---

## 🌿 Git Flow & Branching

- **Main Branch**: The `main` branch is protected and contains the stable release-ready code.
- **Branch Naming**: Use descriptive branch names prefixed by the type of change:
  - Features: `feature/your-feature-name`
  - Bug fixes: `bugfix/your-fix-name`
  - Documentation: `docs/your-doc-update`
  - Chores: `chore/clean-dependencies`

### Pull Request Guidelines
1. Keep PRs focused. A single PR should address a single feature or bug fix.
2. Ensure both backend and frontend applications build locally without errors.
3. Keep dependency additions minimal and documented.
4. Update the `README.md` if your changes introduce new endpoints, environment variables, or workflows.

---

## 🎨 Coding Standards

### Frontend (Next.js & TypeScript)
- Use standard React/TypeScript structures.
- For styling, stick to Tailwind CSS and Framer Motion for clean animations.
- Ensure TypeScript compiles cleanly: `npm run build` or `npx tsc`.

### Backend (FastAPI & Python)
- Write code conforming to [PEP 8](https://peps.python.org/pep-0008/) style guidelines.
- Use explicit type hints for function signatures and FastAPI endpoints.
- Format python files using standard formatters like `black` or `ruff` if possible.

---

## ⚖️ Code of Conduct
We expect all participants to maintain a professional, respectful, and inclusive environment.

If you have questions, please feel free to open a GitHub Issue!
