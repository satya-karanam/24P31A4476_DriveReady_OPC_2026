[README_Voyage_AI_Task2.md](https://github.com/user-attachments/files/35594252/README_Voyage_AI_Task2.md)
# Voyage AI -- Agentic Trip Planner

Voyage AI is an AI-powered trip-planning assistant built with **Python,
the Groq API, and the OpenAI Python SDK**. It helps users plan
personalized trips by providing destination ideas, transportation
comparisons, accommodation suggestions, estimated budgets, itineraries,
and alternatives for unexpected travel changes.

This project is currently a **Google Colab notebook prototype**. It uses
one large language model (LLM) guided by a system prompt that describes
several specialist travel-planning roles.

## Features

-   **Destination recommendations:** suggests destinations and
    attractions based on user preferences.
-   **Transportation guidance:** compares buses, trains, flights, and
    private vehicles.
-   **Accommodation suggestions:** recommends suitable types of
    accommodation based on budget and preferences.
-   **Budget estimation:** estimates costs for travel services and
    organizes trip expenses.
-   **Day-wise itinerary:** creates a structured schedule for a trip.
-   **Route planning guidance:** suggests logical routes and convenient
    destination order.
-   **Weather-aware alternatives:** suggests alternative activities when
    the user mentions possible bad weather.
-   **Trip adjustment support:** helps reorganize plans around delays or
    unexpected changes.
-   **Conversation history:** retains recent messages during the current
    notebook session.
-   **Interactive chatbot:** allows users to ask follow-up travel
    questions continuously.
-   **Function logging:** uses a decorator to log calls to the
    travel-cost function.

## Specialist Roles in the System Prompt

The Voyage AI system prompt describes these travel-planning roles:

1.  **Destination Agent** -- recommends destinations and attractions.
2.  **Transport Agent** -- compares transportation options.
3.  **Accommodation Agent** -- suggests suitable stays.
4.  **Weather Agent** -- considers weather and suggests alternatives.
5.  **Budget Agent** -- estimates and manages trip expenses.
6.  **Route Agent** -- suggests logical travel routes.
7.  **Itinerary Agent** -- prepares day-wise schedules.
8.  **Monitoring Agent** -- helps adjust plans when circumstances
    change.

> **Architecture note:** In this notebook, these are specialist roles
> described in a single system prompt. They are not yet separate
> autonomous agents coordinated by an agent framework.

## Technology Stack

  -----------------------------------------------------------------------
  Technology                          Purpose
  ----------------------------------- -----------------------------------
  Python                              Main programming language

  Google Colab                        Notebook environment

  Groq API                            Provides access to the language
                                      model

  OpenAI Python SDK                   Sends chat-completion requests to
                                      Groq's OpenAI-compatible API

  `json`                              Converts trip dictionaries to and
                                      from JSON

  `functools`                         Supports the function-logging
                                      decorator
  -----------------------------------------------------------------------

**Configured model:** `openai/gpt-oss-120b`

## Project Structure

The current project is provided as a single Google Colab notebook:

``` text
Voyage-AI/
└── Task2.ipynb
```

The notebook is organized into these sections:

1.  Install the required package.
2.  Import libraries.
3.  Retrieve the Groq API key from Colab Secrets, with a hidden
    manual-input fallback.
4.  Initialize the Groq client.
5.  Test basic LLM interaction.
6.  Define the Voyage AI system prompt.
7.  Create a travel-services dictionary.
8.  Store example trip details.
9.  Convert trip details to JSON and back.
10. Define a travel-cost function with default arguments.
11. Configure the advanced Voyage AI assistant prompt.
12. Add a decorator to log function calls.
13. Maintain recent chat history.
14. Run a sample trip-planning request.
15. Start the continuous interactive chatbot.

## Setup and Installation

### 1. Open the notebook

Open [Google Colab](https://colab.research.google.com/) and upload
`Task2.ipynb`, or open the notebook from your GitHub repository.

### 2. Create a Groq API key

1.  Visit the [Groq Console API Keys
    page](https://console.groq.com/keys).
2.  Create an API key.
3.  Copy it and keep it private.

### 3. Configure the Colab Secret

The notebook tries to retrieve the key using these Secret names:

-   `Trip planner`
-   `Trip_planner`

Google Colab Secret names generally cannot contain spaces. Therefore,
create the Secret using this recommended name:

``` text
Trip_planner
```

Steps:

1.  Open the **Secrets** panel in Google Colab (the key icon in the left
    sidebar).
2.  Add a new secret named `Trip_planner`.
3.  Paste your Groq API key as the secret value.
4.  Enable **Notebook access** for the secret.

If neither Secret name is available, the notebook asks for the key using
`getpass`, which hides the typed value. Do not hardcode your API key in
the notebook or commit it to GitHub.

### 4. Run the notebook

Run the notebook cell. It installs the OpenAI SDK, connects to Groq,
runs example requests, and starts the interactive travel assistant.

Example request:

``` text
Plan a 3-day trip from Kakinada to Goa.

We are 2 people.
Our total budget is Rs. 10,000.

Include transportation, accommodation,
food, sightseeing, and a day-wise itinerary.
```

In the interactive chatbot, enter `bye`, `exit`, or `quit` to stop.

## Travel Cost Estimation

The notebook defines a sample dictionary of travel-service estimates:

  Service                  Example estimate (INR)
  ---------------------- ------------------------
  Local sightseeing                         1,000
  Guided tour                               1,500
  Adventure activities                      2,000
  Food package                              1,000
  Local transportation                        800
  Travel assistance                           500

These are example values stored in the notebook for demonstrating
dictionary lookup and cost calculation. They are **not live market
prices or verified quotations**.

The `get_travel_cost(service, quantity=1)` function calculates an
estimate by multiplying the configured service value by the requested
quantity.

## How It Works

1.  The user enters a travel question.
2.  The `chat()` function adds the question to the conversation history.
3.  The notebook sends the system prompt and recent conversation to the
    Groq API.
4.  The configured LLM generates a response using the travel-planning
    instructions.
5.  The assistant returns suggestions and estimated costs in natural
    language.
6.  The conversation history allows follow-up questions within the
    current session.

The notebook keeps the system prompt and a limited number of recent
messages to control the conversation context.

## Current Limitations

This is an early AI travel-planning prototype, not a fully integrated
real-time travel platform.

-   The specialist roles are represented in one system prompt; they are
    not independent agents.
-   No live weather API is connected.
-   No Google Maps or live traffic API is connected.
-   Train, bus, and flight schedules, fares, and availability are not
    retrieved from transport providers.
-   Hotel prices and room availability are not verified through booking
    services.
-   The assistant provides suggestions and estimates; it does not book
    tickets, reserve accommodation, or process payments.
-   Conversation history exists only while the notebook session is
    running.
-   The sample travel-service costs are static demonstration values.

Always verify schedules, prices, weather, availability, and other
important travel information with official providers before making
decisions.

## Future Enhancements

-   Implement independent specialist agents using LangGraph.
-   Integrate Google Maps for route, distance, and travel-time
    information.
-   Connect a live weather API.
-   Integrate transport APIs for current schedules and fares.
-   Connect accommodation APIs for current prices and availability.
-   Add persistent user preferences and trip history.
-   Build automatic monitoring and replanning using reliable live data.
-   Develop a web interface using Streamlit or React with a FastAPI
    backend.

## Security

-   Keep your Groq API key private.
-   Use Google Colab Secrets instead of hardcoding credentials.
-   Never upload API keys to GitHub.
-   If a key is exposed, revoke it and generate a new one.
-   Check your API usage and limits in the Groq Console.

## Disclaimer

Voyage AI is an educational prototype for AI-assisted travel planning.
Its recommendations and estimated costs may be incomplete or inaccurate.
It does not provide confirmed live availability and does not make
bookings or payments. Confirm all important details with official travel
providers.

## Project Information

-   **Project name:** Voyage AI -- Agentic Trip Planner
-   **Notebook:** `Task2.ipynb`
-   **Language:** Python
-   **LLM provider:** Groq
-   **Execution environment:** Google Colab

Add your name, institution, team members, and repository URL here before
publishing the project.
