# Insurance Accessibility for Rural India (Suraksha Sahayak)

A multilingual insurance guide for rural users: an education hub with audio explanations in English, Hindi and Marathi, and a RAG chatbot that answers from a small set of government-scheme and policy documents. Built because scheme paperwork is hard to read, especially for people who prefer voice or a regional language.

> **Not financial or insurance advice.** This is a student project. Answers come from a language model and a handful of source documents, and may be incomplete or out of date. Check scheme details and eligibility with the official provider or a licensed advisor before buying or claiming.

![Education hub](docs/screenshot.png)

## What it does

- **Education hub (React):** cards for health, life, crop and vehicle insurance with "Listen" (edge-tts audio in English, Hindi, Marathi) and "Read more" guides covering Ayushman Bharat, PMFBY and PMJJBY.
- **RAG chatbot ("Suraksha Sahayak"):** retrieves the top 3 chunks from a ChromaDB index of `data/` (Ayushman Bharat, PMFBY, two LIC plans, an insurance glossary) and answers with Gemini, citing the source files.
- **Multilingual chat:** detects the user's language, translates to English for retrieval, and translates the reply back (Groq Llama 3.3 70B); voice notes are transcribed with Whisper on Groq.
- **Guided survey and PDF plan:** a step-by-step questionnaire (name, age, occupation, family, main worry) that ends in a generated PDF recommendation (see limitations about `fpdf`).
- **WhatsApp and Telegram entry points:** a Twilio webhook (`/webhook`) drives the same agent; `app/agents/telegram_bot.py` is a separate Telegram bot using the same RAG and survey code. See `WHATSAPP_SETUP.md`.

## How it works

```mermaid
graph LR
  W[React web app] -->|/api/chat, /api/audio, /api/tts| API[FastAPI]
  WA[WhatsApp via Twilio] -->|/webhook| API
  API --> AG[AgentService: survey, language detect/translate]
  AG --> RAG[Chroma retriever, MiniLM embeddings]
  RAG --> LLM[Gemini 1.5 Flash]
  AG --> DB[(SQLite sessions)]
```

## Quickstart

Requires Python 3.10+ and Node.js 18+. The prebuilt vector index is in `chroma_db/`; run `python scripts/ingest_data.py` to rebuild it from `data/`.

```bash
git clone https://github.com/HarshalAndhale9657/Insurance-Agent.git
cd Insurance-Agent
python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
# create .env (see table), then
uvicorn app.api.server:app --host 0.0.0.0 --port 8000 --reload

# in a second terminal
cd frontend && npm install && npm run dev            # http://localhost:5173
```

| Variable | Used for |
|---|---|
| `GOOGLE_API_KEY` | Gemini answers (RAG) |
| `GROQ_API_KEY` | Translation, language detection, Whisper transcription |
| `TWILIO_ACCOUNT_SID`, `TWILIO_AUTH_TOKEN` | WhatsApp replies (optional) |
| `TELEGRAM_BOT_TOKEN` | Telegram bot (optional) |
| `NGROK_URL` | Public URL for the webhook (optional) |

`tests/` holds `verify_*.py` scripts (RAG, DB, voice, multilingual, WhatsApp flow). They are run directly with `python tests/<name>.py`, not with pytest, and most need the API keys above.

## Tech stack

React 19, Vite, React Router; FastAPI; LangChain, ChromaDB, sentence-transformers (all-MiniLM-L6-v2); Google Gemini 1.5 Flash; Groq (Llama 3.3 70B, Whisper); edge-tts; SQLite; ReportLab; Twilio.

## Limitations

- The Dashboard, Document Vault, Roadmap, Compare and Purchase pages are front-end mock-ups with hard-coded sample data; only the chat, audio and TTS calls reach the backend.
- The knowledge base is five documents. PMJJBY appears in the education text but is not in the retrieval index.
- The frontend calls `http://localhost:8000` directly and CORS is open to all origins, so it is set up for local development only.
- A legacy Streamlit UI (`app/main.py`) and the Dockerfile still target it; the React app is the main interface. `report_service.py` (used for the survey PDF) imports `fpdf`, and the Telegram bot needs `python-telegram-bot`; neither is in `requirements.txt`.

## License

[MIT](LICENSE)
