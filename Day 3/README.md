# 🍰 Sweet Crumbs – AI Bakery Assistant

## 📌 Project Overview
Sweet Crumbs is an AI-powered customer support assistant developed for a home bakery. This project focuses on improving chatbot reliability through prompt engineering, conversation memory, automated testing, temperature experimentation, and Python-based business logic.

It uses LangChain and Groq API with the GPT-OSS 20B model to answer customer questions about bakery products, prices, eggless options, and order requirements.

## 🎯 Objectives
- Improve AI chatbot responses using system prompts.
- Maintain conversation history and remember customer details.
- Perform automated testing of chatbot responses.
- Compare chatbot performance at different temperature settings.
- Implement bakery price calculation using Python.
- Validate the 24-hour advance-order requirement.
- Explore AI agents using LangChain.

## 🛠️ Technologies Used
- Python
- LangChain
- LangChain Groq
- Groq API
- GPT-OSS 20B
- CSV
- Pandas
- Google Colab

## ✨ Features

- **Improved Prompt Engineering:** Uses predefined facts and rules to generate reliable responses.
- **Conversation Memory:** Remembers previous customer interactions.
- **Customer Personalization:** Recalls customer information such as their name.
- **Automated Testing:** Tests chatbot responses against predefined expected keywords.
- **Temperature Testing:** Compares response consistency at temperature 0.3 and 1.0.
- **Price Calculation:** Calculates the total cost based on product quantity.
- **Order Validation:** Checks whether an order satisfies the 24-hour notice requirement.
- **AI Agent Integration:** Uses LangChain's `create_agent` to build a bakery assistant.
- **CSV Test Management:** Stores and manages chatbot test cases using CSV files.

## 🍰 Bakery Menu

| Product | Price |
|---|---:|
| Plum Cake | ₹500 |
| Chocolate Cake | ₹650 |
| Cupcake | ₹80 |

### Bakery Rules
- All cakes have eggless versions.
- Orders require 24 hours' advance notice.
- Delivery time and location are not guaranteed.
- Unknown information is referred to the bakery owner.

## 🧪 Experiments Performed

1. Setting up the GPT-OSS 20B model using Groq.
2. Creating an improved system prompt with bakery facts and rules.
3. Maintaining conversation history using LangChain.
4. Testing customer personalization and memory.
5. Creating 20 initial chatbot test cases.
6. Running automated chatbot tests and calculating pass rates.
7. Comparing chatbot responses at different temperature settings.
8. Implementing Python functions for price calculation.
9. Validating order notice requirements.
10. Creating a LangChain AI agent.
11. Testing multiple customer queries through the agent.
12. Managing test cases using CSV and Pandas.

## 📂 Project Structure

```text
Sweet-Crumbs/
│
├── Sweet_Crumbs_Day1.ipynb
├── Sweet_Crumbs_Day2.ipynb
├── Sweet_Crumbs_Day3.ipynb
├── tests.csv
└── README.md
```

## 📊 Testing and Validation

The project includes automated test cases to check whether the chatbot provides expected information.

Testing covers:
- Bakery product prices.
- Eggless cake availability.
- Order notice requirements.
- Multiple-item price calculations.
- Unsupported product queries.
- Delivery-related questions.
- Customer order-related queries.

The testing function calculates the total number of passed tests and the overall pass percentage.

## 📈 Learning Outcomes

- Understanding advanced prompt engineering.
- Implementing conversational memory.
- Evaluating LLM responses through automated testing.
- Understanding temperature and response consistency.
- Developing Python-based business logic.
- Working with CSV files and Pandas.
- Creating AI agents using LangChain.
- Improving the reliability of AI-powered customer support systems.

## 🚀 Future Improvements

- Develop a complete bakery chatbot interface.
- Integrate a real-time order management system.
- Store customer details and order history in a database.
- Add online payment functionality.
- Integrate delivery tracking.
- Support more regional languages.
- Connect the AI agent with bakery management tools.

## 👨‍💻 Project Information

**Project:** Sweet Crumbs – AI Bakery Assistant  
**Day:** Day 3  
**Development Environment:** Google Colab  
**LLM:** GPT-OSS 20B via Groq  
**Framework:** LangChain  
**API:** Groq API

---

*Making AI-powered bakery customer support more reliable through memory, automated testing, and intelligent business logic.*
