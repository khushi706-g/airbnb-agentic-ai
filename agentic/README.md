# AI Concierge Agent

A FastAPI service that powers the travel concierge of the Airbnb-style platform. It uses **Google Gemini** through **LangChain** and runs the chat as a **LangGraph** agent that can call tools for live weather and web search.

## Stack

- Python 3.11, FastAPI, Uvicorn
- LangChain Core 1.x, LangGraph 1.x, `langchain-google-genai` 4.x
- Google Gemini, model `gemini-3.5-flash-lite`
- Tavily (`tavily-python`) for restaurant and activity search
- OpenWeather, with Open-Meteo as a fallback, for forecasts
- SQLAlchemy + MySQL for chat history

All dependencies are listed in `requirements.txt`.

## Configuration (`agentic/.env`)

| Variable | Required | Purpose |
|---|---|---|
| `GEMINI_API_KEY` | Yes, for AI answers | Google Gemini API key ([get one](https://aistudio.google.com/apikey)) |
| `TAVILY_API_KEY` | Optional | Live web search for restaurants and activities. Without it, search falls back to placeholder results. |
| `OPENWEATHER_API_KEY` | Optional | Weather forecasts. Without it, Open-Meteo is used. |
| `DATABASE_URL` | Optional | MySQL URL for chat history. Set automatically by `docker-compose.yml`. Without a database the agent still works, but does not store history. |

## Model

The Gemini model is set in two places:

- `agent/chat_agent.py` → `_get_llm()` (chat agent)
- `agent/providers/llm.py` → `MODEL_NAME` (structured plan generator)

Google retires older models over time (for example, `gemini-2.5-flash` is no longer available to new API keys). If you see a `404 NOT_FOUND` error for the model, change both values to a current model and restart the service.

## Endpoints

| Method | Path | Description |
|---|---|---|
| POST | `/ai/concierge` | Generate a full structured trip plan |
| POST | `/ai/concierge/chat` | Chat with the LangGraph agent (full reply) |
| POST | `/ai/concierge/chat/stream` | Same chat, streamed token by token over SSE |
| POST | `/ai/chat` | Legacy chat endpoint |
| GET | `/ai/history?booking_id=<id>` | Chat history stored for a booking |
| GET | `/ai/health` | Model in use and whether each API key is present |

## How the chat agent works

1. The frontend sends the full chat history and the booking context with every message.
2. If the latest message asks about weather or food and names a city (for example "weather in San Jose"), the agent fetches that data first.
3. All instructions and fetched data are merged into one system instruction, as Gemini requires.
4. LangGraph runs `call_model` → (`call_tools` → `call_model`)* until Gemini returns a final answer. Gemini 3 thought signatures on tool calls are handled by `langchain-google-genai`.
5. The reply is returned in full or streamed over SSE.

## Troubleshooting

- **"I couldn't reach the language model"**: check `GET /ai/health`, then look at `docker compose logs agent`. A `404 NOT_FOUND` means the model name needs updating (see *Model* above).
- **Restaurant links point to `example.org`**: Tavily is not installed or the key is missing. Check that `tavily-python` is in `requirements.txt` and rebuild with `docker compose up -d --build agent`.
- **After changing `requirements.txt`**, rebuild the image. A restart is not enough.