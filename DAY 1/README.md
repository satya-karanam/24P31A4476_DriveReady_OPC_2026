Voyage AI -- Real-Time Agentic Trip Planner
Voyage AI is an AI-powered travel-planning assistant built with
Python, LangChain, and Groq. It helps users create personalized trip
plans based on their destination, budget, duration, group size, and
interests.

The current version is a Google Colab prototype. It uses one large
language model (LLM) with a system prompt that assigns specialist
travel-planning roles. It is a starting point for a future multi-agent
travel-planning system.
Features
- Destination recommendations: suggests destinations and
  attractions based on user preferences.
- Transportation guidance: compares possible travel modes such as
  buses, trains, flights, and private vehicles.
- Accommodation suggestions: recommends suitable types of stays
  based on budget and preferences.
- Budget estimation: organizes estimated expenses for transport,
  accommodation, food, activities, and miscellaneous costs.
- Day-wise itinerary: creates an organized schedule for the trip.
- Weather-aware suggestions: proposes alternatives for potentially
  bad weather when the user provides that context.
- Trip adjustment support: helps reorganize plans for delays or
  other unexpected changes.
- Interactive travel assistant: accepts travel questions in a
  continuous input loop.
- Prompt Guard check: includes an optional security test using a
  Prompt Guard model.
Technology Stack
  Technology         Purpose
  Python             Main programming language
Google Colab       Notebook execution environment
Groq API           Access to the language model
langchain_groq   LangChain integration for Groq
groq             Groq Python client, including the Prompt Guard test

LLM configured in the notebook: openai/gpt-oss-120b
Project Structure
This prototype is currently provided as a single Google Colab notebook:
Voyage-AI/
└── Task1.ipynb
The notebook contains the following sections:
1. Install required libraries.
2. Import Python packages.
3. Load the Groq API key from Colab Secrets, with a secure manual-input
   fallback.
4. Initialize the Groq language model.
5. Define the Voyage AI system prompt and specialist roles.
6. Create the ask() function.
7. Define ten travel-planning test cases.
8. Run the test cases.
9. Run the Prompt Guard security test.
10. Start the interactive travel planner.
Setup and Installation
1. Open the notebook
Open the notebook in Google Colab
or upload Task1.ipynb to Colab.
2. Create a Groq API key
1. Visit the Groq Console API Keys
   page.
2. Create an API key.
3. Copy the key and keep it private.
3. Configure Google Colab Secrets
The notebook looks for a Colab Secret named:
Trip_planner
To add it:
1. Open the Secrets panel in Google Colab (key icon in the left
   sidebar).
2. Add a secret named Trip_planner (use the underscore; do not use a
   space).
3. Paste your Groq API key as the secret value.
4. Enable Notebook access for that secret.
If the secret is not found, the notebook asks for the API key using a
hidden password-style input. Do not paste your API key into public code,
notebooks, screenshots, or GitHub files.
4. Run the notebook
Run the notebook cell. It installs the dependencies, initializes the
model, runs the ten sample test cases, attempts the Prompt Guard check,
and then starts the interactive travel planner.

When prompted:
- Enter a travel request, for example:
  Plan a 3-day trip from Kakinada to Goa for two people within Rs. 10,000.
- Enter exit, quit, or stop to leave the interactive loop.
Note: The ten sample test cases run before the interactive input
loop. This makes the initial run longer and uses API requests. You can
remove or comment out the test-case loop if you want to start directly
with interactive use.

Example Requests
Plan a 3-day trip from Kakinada to Goa.
My budget is Rs. 10,000 for 2 people.
Include transportation, accommodation, food,
tourist attractions, and a day-wise itinerary.
Suggest five affordable weekend destinations
near Andhra Pradesh. My budget is Rs. 3,000 per person.
Plan a 4-day group trip from Vijayawada to Kerala.
We are 6 friends and our total budget is Rs. 60,000.
How It Works
1. The user enters a travel-planning question.
2. The ask() function sends the system prompt and user question to
   the Groq-hosted LLM through LangChain.
3. The system prompt guides the model to consider destination,
   transport, accommodation, weather, budget, routes, itinerary, and
   plan adjustments.
4. The model returns a natural-language travel plan.
5. The interactive loop allows the user to ask follow-up questions.
Current Limitations
This is an early LLM-based prototype, not yet a fully connected
real-time booking or autonomous multi-agent platform.
- The specialist agents are roles described in one system prompt.
  They are not separate autonomous agents coordinated by an agent
  framework.
- Weather information is not fetched from a live weather API.
- Transport schedules, fares, traffic, and ticket availability are not
  retrieved from live transport providers.
- Hotel prices and availability are not verified through hotel or
  booking APIs.
- The assistant provides suggestions and estimates; it does not book
  tickets, reserve hotels, or process payments.
- The Prompt Guard section is a separate model check. Its availability
  and output depend on the configured Groq model and API access.
Always verify travel prices, schedules, weather, safety guidance, and
availability with official providers before making travel decisions.
Future Enhancements
- Add live weather information through a weather API.
- Integrate Google Maps for routes, distances, and travel-time
  estimates.
- Connect transport data providers for current schedules and fares.
- Integrate hotel and accommodation APIs for live prices and
  availability.
- Build independent specialist agents using LangGraph.
- Add persistent trip details and conversation memory.
- Add automatic monitoring and replanning when connected to reliable
  live data sources.
- Develop a web interface using Streamlit or React with a FastAPI
  backend.
Security
- Keep the Groq API key private.
- Use Google Colab Secrets rather than hardcoding credentials.
- Do not commit API keys to GitHub.
- If an API key is exposed, revoke it and create a replacement.
- Review API usage and provider limits in the Groq Console.
Disclaimer
Voyage AI is an educational prototype intended to demonstrate
AI-assisted travel planning. It does not guarantee the accuracy of
estimated costs or travel recommendations. It does not make bookings or
payments. Confirm all important details with official travel providers.
Author / Project Details
- Project: Voyage AI -- Real-Time Agentic Trip Planner
- Environment: Google Colab
- Primary language: Python
- LLM provider: Groq
Add your name, institution, team members, and repository link here if
you are publishing the project on GitHub.
