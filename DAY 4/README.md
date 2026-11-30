[README_Voyage_AI_Task4.md](https://github.com/user-attachments/files/35595093/README_Voyage_AI_Task4.md)
# Voyage AI -- Agentic Trip Planner (Task 4)

Voyage AI is a conversational trip-planning prototype built with Python,
LangChain, Groq, and Google Sheets. It helps users explore travel
options, estimate selected travel-service costs, and store trip requests
in a spreadsheet.

This README describes the functionality implemented in the uploaded
`Task4.ipynb` notebook.

## 1. Project Overview

The notebook creates a LangChain agent powered by the Groq-hosted
`openai/gpt-oss-120b` model. A system prompt assigns the assistant
several specialist travel-planning responsibilities, while three tools
provide cost calculation, general transport recommendations, and Google
Sheets trip-request storage.

### Main objectives

-   Understand a traveler's trip requirements.
-   Provide destination and itinerary guidance through the LLM.
-   Recommend general transport options.
-   Calculate estimates for a predefined set of travel services.
-   Validate trip-request details with Pydantic.
-   Save complete trip requests to Google Sheets when explicitly
    requested.
-   Maintain conversation history during the interactive chat.
-   Demonstrate agent execution, structured output, and basic edge-case
    tests.

## 2. Technologies Used

  Technology              Purpose
  ----------------------- ----------------------------------------------------
  Python                  Main programming language
  Google Colab            Notebook execution environment
  LangChain               Agent and tool orchestration
  Groq                    LLM inference provider
  `langchain-groq`        LangChain integration for Groq
  `openai/gpt-oss-120b`   Language model configured in the notebook
  Pydantic                Trip-request data validation and structured output
  gspread                 Google Sheets integration
  Google Colab Secrets    Secure API-key access
  Google authentication   Authorizes access to Google Sheets

## 3. Features Implemented

### 3.1 LLM-powered travel assistant

The notebook initializes `ChatGroq` with:

-   Model: `openai/gpt-oss-120b`
-   Temperature: `0.2`
-   Maximum retries: `3`

The system prompt describes the assistant as Voyage AI and gives it
specialist responsibilities for orchestration, destinations, transport,
accommodation, weather considerations, budgeting, routes, itineraries,
and monitoring changes.

These are roles described in one LLM's system prompt. They are not
separate autonomous agents.

### 3.2 Travel cost calculation

The `calculate_travel_cost` tool calculates the cost of a service using
a static dictionary of sample rates.

  Service                  Sample cost per unit
  ---------------------- ----------------------
  Local sightseeing                      ₹1,000
  Guided tour                            ₹1,500
  Adventure activities                   ₹2,000
  Food package                           ₹1,000
  Local transportation                     ₹800
  Travel assistance                        ₹500

The tool accepts a service name and quantity, checks whether the service
exists, validates that quantity is at least one, and returns the
estimated total.

These are illustrative values in the notebook, not live supplier prices.

### 3.3 Transport recommendations

The `recommend_transport_options` tool gives general guidance for:

-   Train
-   Bus
-   Flight
-   Private car

It accepts an origin, destination, and transport preference. It does not
retrieve live schedules, fares, seat availability, or booking
information.

### 3.4 Google Sheets trip-request storage

The notebook authenticates the Google account through Colab and uses
`gspread` to open or create a spreadsheet named **Voyage AI Trip
Requests**.

The first worksheet is initialized with these columns:

-   `traveler_name`
-   `origin`
-   `destination`
-   `travelers`
-   `duration_days`
-   `travel_date`
-   `budget`
-   `preferences`
-   `estimated_total_cost`

The `save_trip_request` tool validates the submitted details and appends
them as a new row. The system prompt instructs the agent to use this
tool only when the traveler explicitly asks to save the request and the
required details are available.

### 3.5 Pydantic validation

The `TripRequest` model validates the trip information:

-   At least one traveler.
-   At least one travel day.
-   Budget greater than zero.
-   Estimated total cost greater than or equal to zero.
-   Traveler name, origin, destination, date, and preferences are
    provided as fields.

The notebook also demonstrates structured extraction using
`llm.with_structured_output(TripRequest)`.

### 3.6 Conversation history

The `chat()` function stores the messages returned by the agent in a
history list. This allows the interactive chatbot to use earlier
messages in the same session.

### 3.7 Testing and execution inspection

The notebook includes:

-   Direct travel-cost tool test.
-   Direct transport recommendation test.
-   Sample agent questions.
-   Edge cases for an unavailable service and invalid quantity.
-   Pydantic validation test for zero travelers.
-   A test with incomplete trip information.
-   Structured-output extraction example.
-   Comparison of a poorly described tool and a clearly described tool.
-   Agent execution trace inspection.
-   Counts of AI messages and tool messages in the trace.

## 4. Project Workflow

1.  Install the required Python packages.
2.  Load the Groq API key from Google Colab Secrets.
3.  Initialize the Groq chat model.
4.  Authenticate the Google account and connect to Google Sheets.
5.  Create or open the trip-request spreadsheet.
6.  Define the static travel-service rates.
7.  Define the Pydantic trip-request model.
8.  Create the cost, transport, and save-request tools.
9.  Configure the Voyage AI system prompt.
10. Create the LangChain agent.
11. Run sample questions, tool tests, and validation tests.
12. Inspect structured output and the agent trace.
13. Start the interactive chatbot.

## 5. Setup and Execution

### Requirements

-   A Google account.
-   A Google Colab notebook.
-   A Groq API key.
-   Permission to access Google Sheets through the Google account.

### Step 1: Open the notebook

Upload or open `Task4.ipynb` in Google Colab.

### Step 2: Configure the Groq API key

1.  Open the **Secrets** panel in Google Colab.
2.  Add a Secret with the exact name `Tripplanner`.
3.  Paste your Groq API key as the Secret value.
4.  Enable **Notebook access** for the Secret.

The notebook reads the key using:

``` python
from google.colab import userdata

api_key = userdata.get("Tripplanner")
```

Do not paste your API key into the notebook source or publish it in the
repository.

### Step 3: Run the notebook

Run the notebook cell. When prompted, complete Google account
authentication so the notebook can access Google Sheets.

The notebook will open an existing spreadsheet named
`Voyage AI Trip Requests` or create one if it cannot find it.

### Step 4: Use the chatbot

After the tests finish, the interactive chatbot starts. Example prompts:

``` text
Plan a 3-day trip from Kakinada to Goa for two people.
Suggest train travel from Kakinada to Goa.
Calculate the cost of two guided tours.
I want to save my trip request.
```

Type `exit`, `bye`, or `quit` to stop the interactive loop.

## 6. Example Trip Request

The notebook includes this sample trip data:

  Field                  Example value
  ---------------------- ----------------------------------------
  Traveler name          Satya
  Origin                 Kakinada
  Destination            Goa
  Travelers              2
  Duration               3 days
  Travel date            2026-12-28
  Budget                 ₹10,000
  Preferences            Beaches, sightseeing and budget travel
  Estimated total cost   ₹8,000

This is demonstration data used by the notebook.

## 7. Google Sheets Data Storage

When a complete trip request is explicitly submitted for saving, the
notebook validates the fields and appends a row to the first worksheet.

The spreadsheet URL is printed by the notebook after setup. Access to
the spreadsheet depends on the Google account used during authentication
and its sharing permissions.

## 8. Current Scope and Limitations

This notebook is a functional prototype, not a complete live
travel-booking platform.

-   The specialist travel responsibilities are represented in one LLM
    system prompt; they are not implemented as independent autonomous
    agents.
-   Travel-service costs are static sample values.
-   Transport suggestions are general recommendations, not live
    timetable or fare results.
-   No live flight, train, or bus API is connected.
-   No live hotel search, hotel availability, or hotel-price API is
    connected.
-   No live weather, traffic, or map-routing API is connected.
-   The notebook does not book tickets, reserve accommodation, or
    process payments.
-   The itinerary and destination guidance are generated by the LLM and
    should be independently checked before travel.

## 9. Possible Future Enhancements

-   Implement separate specialist agents and coordinate them with
    LangGraph.
-   Integrate live transport APIs for schedules, fares, and
    availability.
-   Connect hotel-search APIs for accommodation options.
-   Add weather and map-routing services.
-   Add a database for persistent user profiles and trip history.
-   Add budget optimization and alternative itinerary generation.
-   Build a web interface using FastAPI and React.
-   Add authentication, logging, and deployment configuration.

## 10. Project Structure

``` text
Voyage-AI/
├── Task4.ipynb
└── README.md
```

The current Task 4 implementation is contained in a single Google Colab
notebook.

## 11. Security Notes

-   Keep the Groq API key in Google Colab Secrets.
-   Do not commit API keys, credentials, or private spreadsheet data to
    GitHub.
-   Review Google Sheets sharing permissions before sharing the
    spreadsheet.
-   Revoke or rotate credentials if they are accidentally exposed.

## 12. Conclusion

Voyage AI Task 4 demonstrates an LLM-powered travel-planning assistant
with LangChain tools, Pydantic validation, Google Sheets integration,
conversation history, structured output, and execution-trace inspection.
It provides a foundation for extending the prototype into a more
complete multi-agent travel-planning application with live external
services.
