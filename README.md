# 🎬 Brand Guardian AI

So this one came from a real problem — how do you know if a YouTube ad 
actually follows FTC guidelines? You'd have to watch it, read the transcript, 
cross-check the rules... manually. Every. Single. Time.

Yeah, no. I built something to do that instead.

## What it does

You give it a YouTube video URL. It pulls the speech transcript and reads 
all the on-screen text, then checks everything against FTC compliance rules 
and YouTube's ad specs. It flags violations, tells you how bad they are, 
and gives you a structured audit report.

The "90% faster" claim isn't made up — manually auditing one 
video used to take 15-20 mins. This does it in under 2.

## How it's actually built

It's a stateful pipeline — think of it like a chain of decisions, 
not just one big prompt.

- Pulls video transcript using Azure Video Indexer + yt-dlp
- Runs OCR to catch on-screen text too (not just speech)
- Hits a RAG system to fetch the relevant FTC/YT rules for that content
- Classifies violations by category and severity
- Dumps everything into a structured audit report
- Logs every agent step via LangSmith so you can see exactly what happened

Oh and it's deployed as a FastAPI app with full observability — 
Azure Monitor + OpenTelemetry — because what's the point if you can't 
debug it in production?

---

## Features

- **Multimodal Analysis** — Audits both speech transcripts and on-screen OCR text
- **RAG-Powered Compliance** — Retrieves FTC and YouTube Ad rules semantically via Azure AI Search
- **Violation Classification** — Categorizes issues by type (e.g. FTC Disclosure) and severity (CRITICAL / WARNING)
- **Stateful LangGraph Workflow** — Typed `VideoAuditState` with error-resilient node fallbacks
- **Production-Ready API** — FastAPI with Pydantic validation and session-based tracking
- **Full Observability** — LangSmith agent tracing + Azure Monitor OpenTelemetry

---

## Tech Stack

| Layer | Technologies |
|---|---|
| **Agent Orchestration** | LangGraph, LangChain |
| **LLM & Embeddings** | Azure OpenAI (GPT-4, text-embedding-3-small) |
| **Video Processing** | Azure Video Indexer, yt-dlp |
| **Knowledge Base** | Azure AI Search, PyPDF |
| **Backend API** | FastAPI, Uvicorn, Pydantic |
| **State & Storage** | Redis, PostgreSQL, Azure Blob Storage |
| **Observability** | LangSmith, Azure Monitor, OpenTelemetry |
| **Infra** | Docker, python-dotenv |

---

## Project Structure

brand-guardian-ai/
├── pipeline/
│   ├── nodes.py          # each step in the audit pipeline
│   ├── edges.py          # decision logic between steps
│   └── workflow.py       # LangGraph graph definition
├── retriever/
│   └── compliance_rag.py # fetches FTC/YT rules
├── extractor/
│   ├── transcript.py     # Azure Video Indexer
│   └── ocr.py            # on-screen text
├── main.py               # FastAPI app
├── requirements.txt
└── README.md



