
# DocShield AI

An AI-oriented document verification platform designed to analyse uploaded documents and highlight potentially suspicious patterns.

## Overview

DocShield AI aims to assist users in reviewing the authenticity of digital documents through PDF and image analysis.

The application provides a web interface for uploading documents, requesting analysis, and viewing findings and risk-related information returned by the backend.

## Key Features

- Upload PDF and image files.
- Validate supported file formats.
- Submit documents for PDF or visual analysis.
- Display analysis findings.
- Present risk scores and risk levels when returned by the backend.
- Visualize analysis heatmaps when available.
- Access analysis history.
- Monitor backend connectivity.

## Technology Stack

**Frontend**
- React
- TypeScript
- Vite
- CSS

**Backend**
- Python
- FastAPI
- Uvicorn

**Document Processing**
- PyMuPDF
- Pillow
- python-multipart

## Project Structure

```text
docshield_ai/
├── backend/
│   └── requirements.txt
├── docs/
├── docshield_ai/
├── frontend/
│   └── src/
├── docshield_test.png
└── README.md
```

Update this structure based on the actual files.

## Getting Started

### Backend

```bash
cd backend
pip install -r requirements.txt
uvicorn main:app --reload
```

### Frontend

```bash
cd frontend
npm install
npm run dev
```

## API Endpoints

The frontend currently integrates with these analysis routes:

| Method | Endpoint | Purpose |
|---|---|---|
| POST | /api/pdf-analysis | PDF analysis |
| POST | /api/visual-analysis | Image analysis |
| POST | /api/risk-score | Risk scoring |
| GET | /api/history | Analysis history |
| GET | /api/health | Backend status |

Confirm these routes against the backend implementation.

## Project Status

Academic/team development project.

## Disclaimer

Analysis findings should be treated as indicators for further review, not definitive proof of document fraud. Critical documents should be verified with their issuing organizations.
