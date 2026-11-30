[README (1).md](https://github.com/user-attachments/files/35595477/README.1.md)
# Voyage AI – Agentic Trip Planner (Task 5)

Voyage AI is a prototype trip-planning assistant built in a single Google Colab notebook (`Task5.ipynb`). It combines a Groq-hosted LLM, a LangChain agent with tools, a TF-IDF based FAQ retriever (RAG), per-user conversation memory, and Google Sheets logging of trip requests.

> **Prototype notice:** Voyage AI does not make bookings or payments, and it has no live data for fares, schedules, hotel availability, traffic or weather. All prices are sample values, not real quotes.

---

## Features

- **Conversational trip planning** – suggests destinations, attractions, transport options, rough costs and day-wise itineraries.
- **Tool-calling agent** – the LLM decides when to call tools for costs, transport, destinations, FAQ lookup and saving trips.
- **RAG over an FAQ knowledge base** – 17 FAQ entries indexed with TF-IDF (unigrams + bigrams); the top 3 matches by cosine similarity are returned as context.
- **Thread-based memory** – each `thread_id` keeps its own conversation history (via `InMemorySaver`), so different users don't share context.
- **Google Sheets integration** – saves trip requests (only when the user explicitly asks) to a sheet named `Voyage AI Trip Requests`.
- **Pydantic validation** – trip data is validated before being written (e.g. travelers ≥ 1, duration ≥ 1, budget > 0).
- **Guardrails** – the system prompt forbids claiming bookings, payments, live prices or live weather, and out-of-scope requests (bank balance, flight booking, live weather) are declined.
- **Built-in test suite** – scripted tests for the basic agent, RAG, memory, out-of-scope handling, a CSV-driven evaluation, and an execution trace.
- **Interactive chatbot loop** – a terminal-style chat at the end of the notebook (`exit`, `quit` or `stop` to end).

---

## Tech Stack

| Component | Technology |
|-----------|------------|
| Runtime | Google Colab (Python 3) |
| LLM | Groq – `openai/gpt-oss-120b` (temperature 0.2) via `langchain_groq` |
| Agent framework | LangChain `create_agent` + LangGraph `InMemorySaver` |
| Retrieval | scikit-learn `TfidfVectorizer` + `cosine_similarity` |
| Data validation | Pydantic |
| Storage | Google Sheets via `gspread` |

---

## Agent Tools

| Tool | Description |
|------|-------------|
| `calculate_travel_cost(service, quantity)` | Estimates cost from sample prices (₹): local sightseeing 1000, guided tour 1500, adventure activities 2000, food package 1000, local transportation 800, travel assistance 500. |
| `recommend_transport_options(origin, destination, preference)` | Returns general notes on train, bus, flight or car options. |
| `recommend_destinations(destination)` | Lists attractions for Goa, Hyderabad, Vizag and Jaipur; generic suggestions for other places. |
| `log_trip_request(...)` | Validates and appends a trip request row to Google Sheets. |
| `search_travel_faq(question)` | TF-IDF retrieval over the Voyage AI FAQ knowledge base. |

### Google Sheet columns

`traveler_name`, `origin`, `destination`, `travelers`, `duration_days`, `travel_date`, `budget`, `preferences`, `estimated_total_cost`

---

## Setup

### 1. Get a Groq API key
Create a key at [console.groq.com](https://console.groq.com).

### 2. Add it as a Colab Secret
In Colab, open the **🔑 Secrets** panel and add:

- **Name:** `Tripplanner`
- **Value:** your Groq API key
- Enable **Notebook access** for this notebook.

### 3. Install dependencies
The notebook imports the packages below. If they aren't already present in your Colab runtime, install them in a cell before running:

```bash
pip install langchain langchain-groq langgraph gspread scikit-learn pydantic
```

### 4. Authorize Google
When the notebook runs `auth.authenticate_user()`, sign in with a Google account and grant access to Sheets and Drive. The notebook opens a spreadsheet called `Voyage AI Trip Requests`, or creates it if it doesn't exist.

---

## Running the Notebook

1. Open `Task5.ipynb` in Google Colab.
2. Complete the setup steps above.
3. Run all cells (**Runtime → Run all**).
4. At the end, chat with the assistant in the interactive loop.

### Notebook flow

1. Load the Groq API key and initialize the model
2. Connect to Google Sheets and ensure headers exist
3. Define travel data (services, transport, destinations)
4. Define the `TripRequest` Pydantic model
5. Define the agent tools
6. Build the FAQ knowledge base and TF-IDF retriever
7. Define the system prompt and create the agent with memory
8. Run tests (basic, RAG, thread memory, out-of-scope)
9. Generate `voyage_ai_tests.csv` and run the evaluation
10. Print an execution trace and the Google Sheets URL
11. Start the interactive chatbot

---

## Example Prompts

```
What is Voyage AI and how does it help travelers?
Which places can I visit in Goa?
Does Voyage AI provide live weather?
What is RAG?
Calculate the cost of one guided tour.
My name is Rahul. I want to plan a trip to Goa.
Save my trip: Rahul, Vizag to Goa, 2 travelers, 4 days, 10 Jan, budget 30000, beaches.
```

---

## Testing

The notebook includes:

- **Basic agent test** – general question about Voyage AI.
- **FAQ / RAG tests** – purpose, Goa attractions, live weather, RAG.
- **Thread memory test** – `traveler_rahul` remembers context; `traveler_priya` does not share it.
- **Out-of-scope tests** – bank balance, booking and payment, live weather.
- **CSV evaluation** – 8 questions written to `voyage_ai_tests.csv` and run through the agent.
- **Execution trace** – counts AI messages and tool calls for a cost-calculation query.

> **Note:** The current evaluation marks a test as passed if the response is longer than 10 characters. It checks that the agent responded, not that the answer is correct or matches `expected_topic`. Adding topic or keyword checks would make it a stronger test.

---

## Limitations

- No real bookings, payments, live fares, schedules, hotel availability, traffic or weather.
- Cost figures are fixed sample prices.
- Destination data is limited to four cities; others get generic suggestions.
- Memory is in-process (`InMemorySaver`) and resets when the Colab runtime restarts.
- Despite the "specialist agent" names in the system prompt, this is **one LLM** with tools and instructions, not multiple autonomous agents.
- Colab-specific: relies on `google.colab` for secrets and authentication, so it won't run unchanged outside Colab.

---

## Possible Improvements

- Integrate real weather, flight/train and hotel APIs.
- Replace TF-IDF with embedding-based retrieval and a vector store.
- Persist conversation memory in a database.
- Expand the destination and FAQ datasets.
- Add stronger automated evaluation (keyword/semantic checks).
- Convert the specialist roles into true multi-agent workflows.

---

## Project Files

| File | Description |
|------|-------------|
| `Task5.ipynb` | Main notebook with the full implementation |
| `voyage_ai_tests.csv` | Generated by the notebook; test questions and expected topics |
