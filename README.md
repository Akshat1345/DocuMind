# DocuMind AI

DocuMind AI is a production-focused document intelligence platform that analyzes PDF, DOCX, and image files through a secure API.

It provides:

- structured entity extraction
- document-level sentiment classification
- factual summarization
- document-scoped question answering

The system is designed for real-world document variability, including OCR-heavy scans and noisy formatting.

## Table of Contents

- Overview
- Key Capabilities
- System Architecture
- End-to-End Flows
- API Reference
- RAG and QA Design
- Technology Stack
- Setup and Run
- Configuration
- Testing
- Deployment Notes
- Project Structure
- Troubleshooting
- Security
- License

## Overview

Primary endpoints:

- POST /api/document-analyze
- POST /api/document-qa
- GET /health

Standard flow:

1. Analyze a document with document-analyze.
2. Receive documentId, summary, entities, and sentiment.
3. Ask follow-up questions against that documentId using document-qa.

## Key Capabilities

### 1) Multi-format extraction

- PDF extraction with PyMuPDF as primary engine.
- pdfplumber fallback for difficult PDFs and table-heavy content.
- OCR fallback for scan-like pages using Tesseract.
- DOCX extraction with structure-aware parsing.
- Image extraction with preprocessing plus Tesseract OCR.

### 2) Entity extraction pipeline

Entity fields returned:

- names
- dates
- organizations
- amounts
- emails
- phones

Extraction strategy:

- spaCy baseline NER
- LLM context-aware extraction
- regex fallback patterns for high-confidence entities
- normalization, false-positive filtering, and fuzzy deduplication

### 3) Sentiment classification

Allowed outputs:

- Positive
- Neutral
- Negative

Current approach:

- LLM as primary signal
- VADER as fallback signal
- category-aware guardrails for formal documents

### 4) Summarization

- factual summarization via constrained prompting
- chunk-aware handling for long documents
- extractive fallback when generation is unavailable

### 5) Document-scoped QA

- extracted document text is cached by documentId
- QA retrieves only that document context
- chunk ranking selects relevant context windows
- LLM answers from supplied context only
- citations are returned as chunk labels

## System Architecture

### High-level architecture

```mermaid
flowchart TD
    A[Client or Frontend] --> B[FastAPI API]
    B --> C[API Key Validation]
    C --> D[Payload Decode and Validation]

    D --> E{fileType}
    E -->|pdf| F[PDF Extractor\nPyMuPDF + pdfplumber + OCR fallback]
    E -->|docx| G[DOCX Extractor]
    E -->|image| H[Image Extractor\nPreprocess + Tesseract]

    F --> I[Cleaned Text]
    G --> I
    H --> I

    I --> J[Document Classifier]
    J --> K[NER Engine\nspaCy + LLM + regex]
    J --> L[Sentiment Engine\nLLM + VADER]
    J --> M[Summarizer]

    K --> N[Entity Normalizer and Deduper]
    N --> O[Response Builder]
    L --> O
    M --> O

    O --> P[Cache Analysis Result]
    O --> Q[Cache Document Text for QA]
    O --> R[JSON Response]

    S[QA Request with documentId] --> T[QA Service]
    T --> U[Load Cached Document Text]
    U --> V[Chunk and Rank Context]
    V --> W[LLM Context Answer]
    W --> X[QA Response with Citations]

    Y[(Redis)] --- P
    Y --- Q
    Y --- U
```

### Runtime services

```mermaid
flowchart LR
    subgraph Runtime
      API[api]
      WORKER[celery worker]
      REDIS[(redis)]
    end

    API --> REDIS
    WORKER --> REDIS
```

## End-to-End Flows

### Analyze flow

```mermaid
sequenceDiagram
    participant C as Client
    participant A as API
    participant X as Extractors
    participant N as NLP Pipeline
    participant R as Redis

    C->>A: POST /api/document-analyze
    A->>A: validate x-api-key
    A->>A: decode base64 payload
    A->>X: extract text by file type
    X-->>A: text and metadata
    A->>N: classify, entities, sentiment, summary
    N-->>A: analysis output
    A->>R: cache response
    A->>R: cache document text by documentId
    A-->>C: success response
```

### QA flow

```mermaid
sequenceDiagram
    participant C as Client
    participant A as API
    participant Q as QA Service
    participant R as Redis
    participant L as LLM

    C->>A: POST /api/document-qa
    A->>A: validate x-api-key
    A->>Q: answer_question(documentId, question, topK)
    Q->>R: load document text
    R-->>Q: text payload
    Q->>Q: chunk and score context
    Q->>L: question plus selected chunks
    L-->>Q: grounded answer
    Q-->>A: answer and citations
    A-->>C: QA response
```

## API Reference

### POST /api/document-analyze

Headers:

- x-api-key: YOUR_API_KEY
- Content-Type: application/json

Request body:

```json
{
  "fileName": "sample.pdf",
  "fileType": "pdf",
  "fileBase64": "<base64-encoded-bytes>"
}
```

fileType values:

- pdf
- docx
- image

Success response:

```json
{
  "status": "success",
  "fileName": "sample.pdf",
  "documentId": "<sha256>",
  "summary": "...",
  "entities": {
    "names": [],
    "dates": [],
    "organizations": [],
    "amounts": [],
    "emails": [],
    "phones": []
  },
  "sentiment": "Neutral"
}
```

Error response:

```json
{
  "status": "error",
  "message": "..."
}
```

### POST /api/document-qa

Headers:

- x-api-key: YOUR_API_KEY
- Content-Type: application/json

Request body:

```json
{
  "documentId": "<sha256>",
  "question": "What is the key finding?",
  "topK": 4
}
```

Validation:

- question length: 3 to 1000
- topK: 1 to 8

Success response:

```json
{
  "status": "success",
  "documentId": "<sha256>",
  "question": "What is the key finding?",
  "answer": "...",
  "citations": ["Chunk 1", "Chunk 2"]
}
```

### GET /health

Response:

```json
{
  "status": "healthy",
  "models_loaded": true
}
```

## RAG and QA Design

This codebase currently contains two retrieval layers.

1. Active QA path:

- implemented by the QA service used by POST /api/document-qa
- uses cached document text
- applies chunking and lexical relevance scoring
- uses LLM for grounded answers with citations

2. Semantic RAG module:

- implemented in app/services/rag_service.py
- includes sentence-transformer embeddings
- supports vector similarity retrieval by document namespace
- designed for strict document isolation

Today, API QA is wired to the active QA service. The semantic RAG module is present and ready to integrate as the retrieval backend when needed.

## Technology Stack

Backend:

- Python 3.11
- FastAPI
- Uvicorn
- Redis
- Celery

NLP and extraction:

- spaCy
- Groq API client
- VADER sentiment
- fuzzywuzzy plus python-Levenshtein
- PyMuPDF
- pdfplumber
- pytesseract
- python-docx
- Pillow

Frontend:

- Next.js
- React
- TypeScript
- Tailwind CSS

## Setup and Run

### Prerequisites

- Python 3.11+
- Node.js 18+
- Docker and Docker Compose
- Tesseract support in runtime environment

### Clone and configure

```bash
git clone https://github.com/Akshat1345/DocuMind.git
cd DocuMind
cp .env.example .env
```

Set required values in .env:

- GROQ_API_KEY
- API_KEY

### Run backend stack

```bash
docker compose up --build
```

Default services:

- API: http://localhost:8000
- Redis: localhost:6379
- Worker: celery worker connected to Redis

Health check:

```bash
curl http://localhost:8000/health
```

### Run frontend

```bash
cd frontend
npm install
```

Create frontend/.env.local:

```bash
NEXT_PUBLIC_API_URL=http://localhost:8000
NEXT_PUBLIC_API_KEY=<same value as API_KEY>
```

Start frontend:

```bash
npm run dev
```

Open http://localhost:3000

### First startup note

Initial startup can take longer while models initialize and caches warm up.

## Configuration

Environment variables from .env.example:

Required:

- GROQ_API_KEY
- API_KEY

Runtime:

- REDIS_URL
- ENVIRONMENT
- LOG_LEVEL
- USE_CACHE

LLM mode:

- USE_LOCAL_LLM
- LOCAL_LLM_URL

Request controls:

- MAX_FILE_SIZE_MB
- REQUEST_TIMEOUT_SECONDS

NER model options:

- SPACY_PRIMARY_MODEL
- SPACY_FALLBACK_MODEL

## Testing

Run tests:

```bash
pytest -q tests
```

Coverage includes:

- API authentication and response schema
- extractor behavior
- entity normalization and filtering
- sentiment behavior
- health endpoint checks

## Deployment Notes

Production checklist:

- set a strong API_KEY
- provision Redis
- configure frontend and backend environment variables consistently
- verify CORS settings for deployed frontend domain
- monitor the health endpoint

## Project Structure

```text
.
├── app/
│   ├── config.py
│   ├── dependencies.py
│   ├── main.py
│   ├── extractors/
│   ├── models/
│   ├── processors/
│   ├── routers/
│   ├── services/
│   └── utils/
├── workers/
├── tests/
├── eval/
├── frontend/
├── docker-compose.yml
├── Dockerfile
└── README.md
```

## Troubleshooting

### 401 Unauthorized

- confirm x-api-key is present
- confirm it exactly matches backend API_KEY

### QA cannot find context

- run document-analyze first
- use the returned documentId
- verify Redis availability when caching is enabled

### OCR output quality is poor

- use higher-resolution images
- ensure upright orientation
- verify Tesseract is available in runtime

### Redis unavailable

- analysis endpoint can still run
- cache-dependent QA behavior can degrade

## Security

- API key verification uses timing-safe comparison.
- Keep secrets in environment variables only.
- Never commit .env with real keys.
- Restrict CORS origins in production.

## License

MIT
