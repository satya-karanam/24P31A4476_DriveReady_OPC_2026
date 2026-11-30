[README_Voyage_AI_Task3.md](https://github.com/user-attachments/files/35594497/README_Voyage_AI_Task3.md)
# Voyage AI -- Agentic Trip Planner

Voyage AI is an AI-powered travel-planning assistant built with
**Python, LangChain, and the Groq API**. It helps users plan trips based
on their destination, budget, duration, number of travelers, and
preferences.

The current project is a **Google Colab notebook prototype**. It uses a
Groq-hosted language model, conversation history, a LangChain agent, and
a custom travel-service cost calculator.

## Features

-   **Personalized trip suggestions:** Provides travel ideas based on
    user requirements.
-   **Destination recommendations:** Suggests destinations, attractions,
    and sightseeing activities.
-   **Transportation guidance:** Discusses bus, train, flight, and
    private vehicle options.
-   **Accommodation suggestions:** Recommends suitable types of stays
    based on budget and preferences.
-   **Budget assistance:** Estimates travel expenses and helps organize
    costs.
-   **Day-wise itinerary:** Creates structured trip schedules.
-   **Route guidance:** Suggests logical routes and destination order.
-   **Weather alternatives:** Suggests indoor activities for rainy
    conditions when asked; it does not fetch live weather.
-   **Conversation memory:** Retains recent messages during the current
    notebook session.
-   **Cost calculator tool:** Calculates estimates for supported travel
    services.
-   **CSV evaluation:** Runs simple keyword-based checks on sample
    travel questions.
-   **Interactive chatbot:** Supports follow-up questions until the user
    enters `bye`, `exit`, or `quit`.

## Technology Stack

  Technology              Purpose
  ----------------------- ----------------------------------------------
  Python                  Main programming language
  Google Colab            Notebook execution environment
  LangChain               Prompt, chain, tool, and agent orchestration
  `langchain-groq`        Connects LangChain to Groq-hosted models
  Groq API                Provides language-model inference
  `openai/gpt-oss-120b`   Configured language model
  CSV                     Stores sample evaluation questions
  JSON                    Converts trip details to and from JSON

## Project Structure

``` text
Voyage-AI/
├── Task3.ipynb
└── README.md
```

The notebook is organized into these sections:

1.  Install dependencies and import libraries.
2.  Retrieve the Groq API key from Google Colab Secrets.
3.  Initialize the Groq language model.
4.  Define the Voyage AI system prompt and specialist travel-planning
    roles.
5.  Create the LangChain prompt and LLM chain.
6.  Maintain recent conversation history.
7.  Test conversational memory.
8.  Define travel services and sample trip details.
9.  Convert trip details to and from JSON.
10. Calculate sample travel-service costs.
11. Create a LangChain cost-calculation tool.
12. Create and invoke the Voyage AI agent.
13. Generate `tests.csv` and run keyword-based tests.
14. Optionally compare responses at a higher temperature.
15. Start the interactive chatbot.

## Specialist Roles in the System Prompt

The Voyage AI system prompt describes eight areas of travel-planning
responsibility:

1.  **Destination Agent** -- suggests destinations and attractions.
2.  **Transport Agent** -- discusses transportation options.
3.  **Accommodation Agent** -- suggests suitable stays.
4.  **Weather Agent** -- considers user-provided weather information and
    alternatives.
5.  **Budget Agent** -- estimates expenses and helps manage the budget.
6.  **Route Agent** -- suggests logical travel routes.
7.  **Itinerary Agent** -- prepares day-wise schedules.
8.  **Monitoring Agent** -- helps modify plans when travel circumstances
    change.

> **Architecture note:** These eight roles are instructions within one
> system prompt. They are not eight separately deployed autonomous
> agents. The notebook creates one LangChain agent with a travel-cost
> calculation tool.

## Setup and Installation

### 1. Open the notebook

Open [Google Colab](https://colab.research.google.com/) and upload
`Task3.ipynb`, or open it from your GitHub repository.

### 2. Get a Groq API key

1.  Visit the [Groq Console API Keys
    page](https://console.groq.com/keys).
2.  Create an API key.
3.  Copy the key and keep it private.

### 3. Add the API key to Colab Secrets

The notebook attempts to read the following Secret names:

-   `Trip planner`
-   `Trip_planner`

Google Colab Secret names generally cannot contain spaces. Use this
recommended name:

``` text
Trip_planner
```

Steps:

1.  Open the **Secrets** panel in Google Colab (the key icon in the left
    sidebar).
2.  Add a secret named `Trip_planner`.
3.  Paste your Groq API key as its value.
4.  Enable **Notebook access** for that secret.

If neither Secret is available, the notebook asks for the API key using
hidden input. Do not hardcode your key or commit it to GitHub.

### 4. Run the notebook

Run the notebook cells (the supplied notebook contains the
implementation in one code cell). The code installs the dependencies,
initializes the model, runs example requests and tests, and starts the
interactive chatbot.

## Example Trip

The notebook includes this sample trip configuration:

  Detail        Example value
  ------------- ---------------------------------------
  Traveler      Satya
  Origin        Kakinada
  Destination   Goa
  Travelers     2
  Duration      3 days
  Budget        ₹10,000
  Preferences   Sightseeing, beaches, affordable food

You can ask the assistant questions such as:

``` text
Plan a 3-day trip from Kakinada to Goa
for 2 people within a budget of ₹10,000.

Include transportation, accommodation,
food, sightseeing, and a day-wise itinerary.
```

## Travel Cost Calculator

The notebook contains a sample dictionary of service estimates:

  Service                  Example estimate
  ---------------------- ------------------
  Local sightseeing                  ₹1,000
  Guided tour                        ₹1,500
  Adventure activities               ₹2,000
  Food package                       ₹1,000
  Local transportation                 ₹800
  Travel assistance                    ₹500

The `get_travel_cost(service, quantity=1)` function multiplies the
configured service estimate by the requested quantity. The
`calculate_service_cost` LangChain tool makes this calculation available
to the agent.

These are **static demonstration values**, not live market prices or
verified quotations.

## How It Works

1.  The user enters a travel-related question.
2.  The interactive `ask()` function sends the question and recent
    conversation history to the LangChain prompt chain.
3.  The Groq-hosted model generates a response using the Voyage AI
    system instructions.
4.  The conversation is saved in memory for follow-up questions during
    the session.
5.  The LangChain agent can use the `calculate_service_cost` tool when a
    supported cost calculation is needed.
6.  The notebook's CSV test function checks whether selected keywords
    appear in generated responses.

The notebook uses a separate chain for conversational memory and a
LangChain agent for tool-enabled requests.

## Testing

The notebook creates a file named `tests.csv` containing sample
questions about:

-   Trip itineraries
-   Budget-friendly destinations
-   Transportation
-   Accommodation
-   Sightseeing
-   Rainy-day alternatives
-   Travel expense guarantees

The `run_tests()` function sends each question to the LLM chain and
checks whether the expected keyword appears in the answer.

**Note:** These are basic keyword checks, not comprehensive tests of
factual accuracy, itinerary quality, or travel recommendation
reliability. Results can vary between model responses.

The notebook also includes optional tests with `temperature=1.0`. They
are disabled by default through `RUN_HIGH_TEMP_TESTS = False`. Enabling
them makes additional model requests.

## Current Limitations

This is an educational prototype and does not yet provide verified
real-time travel services.

-   No live weather API is connected.
-   No Google Maps, route, or live traffic API is connected.
-   Train, bus, and flight schedules, fares, and availability are not
    retrieved from transport providers.
-   Hotel prices and room availability are not verified through booking
    services.
-   Travel-service costs are static sample values.
-   The specialist roles are not independent agents.
-   Conversation history is stored in notebook memory and is not
    persistent across sessions.
-   The application does not book tickets, reserve accommodation, or
    process payments.

Always verify travel schedules, prices, weather, and availability with
official providers before making travel decisions.

## Future Enhancements

-   Build separate specialist agents using LangGraph.
-   Integrate Google Maps for routes, distances, and travel times.
-   Connect a live weather API.
-   Integrate transport providers for current schedules and fares.
-   Connect accommodation services for current prices and availability.
-   Add persistent user profiles, preferences, and trip history.
-   Implement automatic monitoring and replanning using reliable live
    data.
-   Develop a web interface using React or Streamlit with a FastAPI
    backend.

## Security

-   Keep your Groq API key private.
-   Store credentials in Google Colab Secrets.
-   Never upload API keys to GitHub.
-   If a key is exposed, revoke it and generate a replacement.
-   Review your API usage and limits in the Groq Console.

## Disclaimer

Voyage AI is an educational AI travel-planning prototype. Its
suggestions and cost estimates may be incomplete or inaccurate. It does
not confirm live availability, make bookings, or process payments.
Confirm important details with official travel providers.

## Project Information

-   **Project:** Voyage AI -- Agentic Trip Planner
-   **Notebook:** `Task3.ipynb`
-   **Language:** Python
-   **Framework:** LangChain
-   **LLM provider:** Groq
-   **Execution environment:** Google Colab

Before publishing, add your name, institution, team members, and GitHub
repository URL if you want them displayed.
