# MBTA Boston Travel Guide

A conversational web app for Boston transit guidance. Ask natural-language questions about getting around the city — by typing or speaking — and receive real-time route recommendations powered by live MBTA data and Claude AI. Responses stream progressively to the browser, and the app can read them aloud in your language.

---

## What It Does

1. **You ask a question** — type or speak something like *"How do I get from South Station to Fenway Park?"*
2. **The server fetches live data** — routes, stops, predictions, and active service alerts are pulled from the [MBTA V3 REST API](https://api-v3.mbta.com) in real time.
3. **Claude reasons over the data** — the live MBTA context is injected into a system prompt and sent to Anthropic's Claude AI, which produces a clear route recommendation.
4. **The response streams to you** — partial tokens appear progressively in the chat thread via Server-Sent Events, so you see the answer being written rather than waiting for the full response.
5. **Optionally listen** — enable text-to-speech (TTS) and the app reads every response aloud using your browser's built-in speech synthesis, matched to your selected language.

---

## Features

| Feature | Details |
|---|---|
| **Conversational chat** | Scrollable message thread, persistent within the browser session |
| **Live MBTA data** | Routes, stops, real-time predictions, and active alerts |
| **Claude AI reasoning** | Recommended route, transfer points, travel time, and alerts in every reply |
| **Streaming responses** | Tokens appear progressively via SSE — no waiting for the full answer |
| **Voice input** | Speak your question; transcription updates the input field in real time |
| **Text-to-speech output** | Responses read aloud with a locale-matched browser voice |
| **10-language support** | English, Spanish, French, Portuguese, Chinese (Simplified & Traditional), Vietnamese, Haitian Creole, Arabic, Russian |
| **Responsive layout** | Works on mobile (320 px) through desktop (1440 px) |
| **Security-first** | API keys stay server-side; CSP headers; 16 KB request size limit |

---

## Tech Stack

| Layer | Technology |
|---|---|
| **Web framework** | [FastAPI](https://fastapi.tiangolo.com/) |
| **ASGI server** | [Uvicorn](https://www.uvicorn.org/) |
| **AI model** | [Anthropic Claude](https://www.anthropic.com/) (`claude-opus-4-5`) via `anthropic` SDK |
| **MBTA data** | [MBTA V3 REST API](https://api-v3.mbta.com/) via `httpx` async client |
| **Templates** | Jinja2 (server-rendered HTML) |
| **Frontend** | Vanilla JavaScript — no frameworks |
| **Speech** | Web Speech API (`SpeechRecognition` + `SpeechSynthesis`) |
| **Validation** | Pydantic v2 |
| **Caching** | `cachetools` TTLCache (30-second in-memory MBTA response cache) |
| **Testing** | pytest + pytest-asyncio + Hypothesis (property-based) |

---

## Project Structure

```
mbta-traveller/
├── app/
│   ├── main.py              # FastAPI app, routes, middleware, lifespan
│   ├── mbta_client.py       # Async MBTA V3 API client with TTL cache
│   ├── claude_client.py     # Claude streaming client (SSE generator)
│   ├── prompt_builder.py    # System prompt assembly from MBTA context
│   ├── models.py            # Pydantic models: ChatRequest, MBTAContext
│   ├── templates/
│   │   └── index.html       # Jinja2 template — full chat UI
│   └── static/
│       ├── chat.js          # Vanilla JS: SSE consumer, voice, TTS, language
│       └── style.css        # Responsive CSS (320–1440 px)
├── tests/
│   ├── test_chat_endpoint.py
│   ├── test_mbta_client.py
│   ├── test_prompt_builder.py
│   └── test_claude_client.py
├── .env.example             # Template for required environment variables
├── requirements.txt         # Pinned runtime + dev dependencies
└── pyproject.toml           # Project metadata, pytest, and Hypothesis config
```

---

## Prerequisites

- **Python 3.11+**
- An **Anthropic API key** — get one at [console.anthropic.com](https://console.anthropic.com/)
- An **MBTA API key** (optional but recommended to avoid rate limits) — register at [api-v3.mbta.com](https://api-v3.mbta.com/register)

---

## Setup

### 1. Clone and enter the project

```bash
git clone <your-repo-url>
cd mbta-traveller
```

### 2. Create a virtual environment

```bash
python -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure environment variables

```bash
cp .env.example .env
```

Open `.env` and fill in your keys:

```env
ANTHROPIC_API_KEY=sk-ant-...        # Required — app won't start without this
MBTA_API_KEY=your_mbta_key_here     # Optional — omit for unauthenticated (rate-limited) access
```

> **Security note:** `.env` is never committed to version control. API keys are loaded server-side only and are never exposed to templates or client-side JavaScript.

### 5. Start the development server

```bash
uvicorn app.main:app --reload
```

Open [http://localhost:8000](http://localhost:8000) in your browser.

---

## Usage

### Typing a question

1. Type your question in the text box at the bottom of the page (up to 500 characters).
2. Press **Enter** or click the send button.
3. A loading indicator appears within 200 ms while the server fetches MBTA data and starts streaming from Claude.
4. The response appears token-by-token in the chat thread.

### Speaking a question

1. Click the **microphone button** (shown only if your browser supports `SpeechRecognition` — Chrome/Edge recommended).
2. Speak your question; your words appear in the input field in real time.
3. Click the microphone button again to stop, then send as usual.

### Changing language

Use the **language selector** dropdown to choose from:

| Code | Language |
|------|----------|
| `en` | English |
| `es` | Español |
| `fr` | Français |
| `pt` | Português |
| `zh-CN` | 中文（简体）|
| `zh-TW` | 中文（繁體）|
| `vi` | Tiếng Việt |
| `ht` | Kreyòl ayisyen |
| `ar` | العربية |
| `ru` | Русский |

Changing the language updates both the speech recognition locale and the TTS voice. Claude always replies in English regardless of input language, but acknowledges your query language at the start of each response.

### Enabling text-to-speech

Click the **TTS toggle button** (shown only if your browser supports `speechSynthesis`). When enabled, every completed assistant response is read aloud using a voice that best matches your selected language. Changing the language mid-utterance cancels the current speech and switches to the new voice.

---

## How the Request Pipeline Works

```
Browser
  └─ POST /chat  {message, language}
        │
        ▼
  FastAPI (main.py)
  ├── Validates body size ≤ 16 KB
  ├── Parses ChatRequest (Pydantic)
  │
  ├── MBTAClient.fetch_context(message)
  │     ├── Checks 30-second in-memory cache
  │     └── Queries MBTA V3: /routes, /stops, /predictions, /alerts
  │
  ├── build_prompt(mbta_context, message)
  │     └── Assembles system prompt with live MBTA data + instructions
  │
  └── ClaudeStreamingClient.stream(system, message)
        ├── anthropic.messages.stream() with claude-opus-4-5
        ├── Yields  data: <token>\n\n  for each delta
        └── Yields  data: [DONE]\n\n  on completion

Browser JS
  ├── Parses data: lines from ReadableStream
  ├── Appends tokens to the assistant message bubble in real time
  └── On [DONE]: optionally calls speechSynthesis.speak()
```

---

## Running Tests

```bash
pytest
```

The test suite includes:

- **Unit tests** — `MBTAClient`, `PromptBuilder`, `ClaudeStreamingClient` in isolation with mocked HTTP calls
- **Integration tests** — full `/chat` round-trip with mocked MBTA and Claude, verifying SSE format, headers, and error conditions
- **Property-based tests** — Hypothesis-generated inputs validating 18 correctness properties (secrets never in output, cache idempotence, CSP headers always present, etc.)

To run a specific test file:

```bash
pytest tests/test_mbta_client.py -v
```

---

## Environment Variables Reference

| Variable | Required | Description |
|---|---|---|
| `ANTHROPIC_API_KEY` | **Yes** | Anthropic API key. The app raises a startup error and refuses to start if this is missing. |
| `MBTA_API_KEY` | No | MBTA V3 API key. Without it, requests are unauthenticated and subject to rate limits. |

---

## Security

- **API keys are server-side only.** They are loaded from environment variables via `python-dotenv` and never passed to Jinja2 template context or any JavaScript file.
- **Content-Security-Policy** headers are set on all `/chat` responses (`default-src 'self'; script-src 'self'`). No inline scripts are used anywhere.
- **Request body size** is limited to 16 KB by middleware before any application logic runs. Larger payloads receive HTTP 413.
- **MBTA API key** is sent as an HTTP header (`x-api-key`), not as a query parameter, to avoid accidental logging exposure.

---

## API Reference

### `POST /chat`

Accepts a JSON body and returns a Server-Sent Events stream.

**Request**

```json
{
  "message": "How do I get from South Station to Fenway Park?",
  "language": "en"
}
```

| Field | Type | Required | Description |
|---|---|---|---|
| `message` | string | Yes | User's transit question (1–16,000 characters) |
| `language` | string | No | BCP-47 locale code, default `"en"` |

**Response stream** (`text/event-stream`)

```
data: The fastest way is to take the Red Line...\n\n
data:  Transfer at Park Street...\n\n
...
data: [DONE]\n\n
```

**Error responses**

| Condition | Status |
|---|---|
| Body > 16 KB | 413 |
| Missing / empty `message` | 422 |
| Claude timeout or error | 500 |

---

## Contributing

1. Fork the repository and create a feature branch.
2. Install dev dependencies: `pip install -r requirements.txt`
3. Make your changes and add tests covering new behaviour.
4. Run `pytest` and ensure all tests pass.
5. Open a pull request with a clear description of the change.

---

## License

MIT — see `LICENSE` for details.
