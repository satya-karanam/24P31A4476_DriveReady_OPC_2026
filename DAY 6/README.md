[Uploading README_Task6.md…]()
# Voyage AI – Intent Classification & Conditional Routing (Task 6)

This notebook (`Task6.ipynb`) extends the Voyage AI trip-planning prototype with a **LangGraph workflow** that classifies each user message and routes it to the right specialist handler. It uses a Groq-hosted LLM, a TF-IDF FAQ knowledge base for retrieval, and Google Sheets for saving trip requests.

> **Prototype notice:** Voyage AI does not make bookings or payments, and it has no live data for fares, schedules, hotel availability or weather. All prices are sample values, not real quotes.

---

## How It Works

```
                    ┌──────────────┐
   user message ──▶ │   classify   │  (keyword-based intent detection)
                    └──────┬───────┘
                           │ conditional edge: route_request()
          ┌────────────────┼────────────────┐
          ▼                ▼                ▼
     ┌─────────┐      ┌─────────┐      ┌─────────┐
     │   faq   │      │  trip   │      │  other  │
     └────┬────┘      └────┬────┘      └────┬────┘
          │                │                │
          └────────────────┴────────────────┘
                           ▼
                          END
```

| Intent | Handler | What it does |
|--------|---------|--------------|
| `faq` | `faq_agent` | Retrieves the top 3 matching FAQ entries with TF-IDF and asks the LLM to answer using only that context. |
| `trip` | `trip_planning_agent` | Builds a prompt with sample destinations, transport notes and service costs, then asks the LLM for a plan, or for any missing details. Saves to Google Sheets only if the user explicitly asks. |
| `other` | `other_agent` | Politely replies and explains what Voyage AI can help with. |

**Graph state** (`VoyageAIState`): `message`, `intent`, `reply`.
**Memory:** the graph is compiled with `MemorySaver`, and each call uses a `thread_id`.

### Intent classification

`classify_intent()` uses **keyword rules**, not an LLM, to avoid Groq's `tool_choice` error that can occur with `with_structured_output()`. The order is:

1. If the message contains trip keywords (e.g. "plan a trip", "travel to", "itinerary", "holiday", "visit") → `trip`
2. Else if it contains FAQ keywords (e.g. "what is", "how does", "explain", "features", "voyage ai") → `faq`
3. Else if it contains general travel words (e.g. "destination", "budget", "transport") → `trip`
4. Otherwise → `other`

Trip intent takes priority when both kinds of keywords appear.

---

## Tech Stack

| Component | Technology |
|-----------|------------|
| Runtime | Google Colab (Python 3) |
| LLM | Groq – `openai/gpt-oss-120b` (temperature 0.2) via `langchain_groq` |
| Workflow | LangGraph `StateGraph` with conditional edges + `MemorySaver` |
| Retrieval | scikit-learn `TfidfVectorizer` (unigrams + bigrams, English stop words) + cosine similarity |
| Storage | Google Sheets via `gspread` |
| Evaluation | pandas |

---

## Setup

### 1. Get a Groq API key
Create one at [console.groq.com](https://console.groq.com).

### 2. Add it as a Colab Secret
In Colab's **🔑 Secrets** panel:

- **Name:** `Tripplanner`
- **Value:** your Groq API key
- Enable **Notebook access**.

### 3. Configure Google Sheets
The notebook asks you to sign in with Google (`auth.authenticate_user()`) and needs Sheets and Drive access.

- It first tries to open a spreadsheet using the hard-coded `SHEET_URL` in the code.
- If that fails (for example, you don't have access), it falls back to opening or creating a spreadsheet named **Voyage AI Trip Requests**.
- It then uses or creates a worksheet called **Trip Requests** with these headers:

`traveler_name`, `origin`, `destination`, `travelers`, `duration_days`, `travel_date`, `budget`, `preferences`, `estimated_total_cost`

> To use your own sheet, replace the value of `SHEET_URL` in section 3 of the notebook.

### 4. Dependencies
The first line of the notebook installs everything:

```bash
%pip install -q -U langchain langchain-core langchain-groq langgraph gspread scikit-learn pandas
```

---

## Running the Notebook

1. Open `Task6.ipynb` in Google Colab.
2. Complete the setup steps above.
3. Run the cell (**Runtime → Run all**).
4. At the end, chat in the interactive loop. Type `exit`, `quit` or `stop` to end.

### Notebook sections

1. Load Groq API key and initialize the LLM
2. Connect to Google Sheets
3. Sample travel data and helper functions (cost calculation, transport, destinations, logging)
4. FAQ knowledge base (17 entries) and TF-IDF retriever
5. Intent classification
6. FAQ, trip planning and "other" handlers
7. LangGraph state, nodes, routing and compilation
8. Test cases (normal, tricky, FAQ retrieval)
9. Intent-classification evaluation, saved to CSV
10. Interactive chat

---

## Testing & Evaluation

- **Normal test cases** – a Goa trip plan, FAQ questions, a destination request, and a budget question.
- **Tricky test cases** – greetings, a LangGraph question, a "travel from X to Y" message, a hotel-booking question, and a project-purpose question.
- **FAQ retrieval test** – prints matched FAQ questions with TF-IDF similarity scores.
- **Evaluation dataset** – 8 labelled messages (expected vs. predicted intent), saved to `voyage_ai_task6_evaluation.csv`. The recorded run reached **100% accuracy** on this set.

### Things to be aware of

- **Small evaluation set.** The 100% result covers only 8 examples, and the classifier is keyword-based, so it will not generalize perfectly.
- **Known misroute.** "I want to travel from Hyderabad to Goa." is classified as `other` because the keyword list has "travel to" but not "travel from". The LLM still gave a helpful reply, but it did not go through the trip planner.
- **Pandas version conflict.** In the recorded run, `pip install -U` upgraded pandas to 3.x, which conflicts with Colab's pinned pandas. As a result, `display(evaluation_df)` raised an `ImportError` in Colab's table renderer, although the data was still shown and the CSV saved. To avoid this, remove `pandas` from the `%pip install` line (or pin `pandas==2.2.3`) and restart the runtime.

---

## Limitations

- No real bookings, payments, live fares, schedules, hotel availability or weather.
- Cost figures are fixed sample prices.
- Intent detection uses fixed keyword lists.
- "Save my trip" currently writes the user's raw message into the `preferences` column and leaves the other columns blank. It does not extract structured trip details.
- Specialist handlers are separate workflow paths using the same LLM with different prompts, not independent autonomous agents.
- Memory is in-process and resets when the runtime restarts. Each handler also treats every message independently, so earlier turns are not passed to the LLM.
- Colab-specific: relies on `google.colab` for secrets and authentication.

---

## Possible Improvements

- Use an LLM or embedding-based classifier (with a keyword fallback).
- Extract structured trip details from the conversation before saving to Sheets.
- Pass conversation history into the handlers so follow-up questions work.
- Add real weather, transport and hotel APIs.
- Replace TF-IDF with embedding-based retrieval.
- Expand the evaluation set and report per-intent precision/recall.

---

## Project Files

| File | Description |
|------|-------------|
| `Task6.ipynb` | Main notebook with the full implementation |
| `voyage_ai_task6_evaluation.csv` | Generated by the notebook; intent classification results |
