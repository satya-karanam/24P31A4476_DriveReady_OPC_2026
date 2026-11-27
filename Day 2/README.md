# 🍰 Sweet Crumbs – AI Bakery Assistant

## 📌 Project Overview
Sweet Crumbs is an AI-powered customer support assistant for a home bakery. This project uses Large Language Models (LLMs) to understand customer queries, classify messages, extract order details, maintain conversation history, and provide accurate information about bakery products and prices.

## 🎯 Objectives
- Implement prompt engineering with system instructions and rules.
- Classify customer messages into different categories.
- Extract order details in JSON format.
- Maintain conversational memory using chat history.
- Manage recent conversation history.
- Create a bakery menu using Python dictionaries.
- Calculate order prices based on item and quantity.
- Build a rule-based AI customer support assistant.

## 🛠️ Technologies Used
- Python
- LangChain
- Groq API
- GPT-OSS 120B
- JSON
- Google Colab

## ✨ Features

- **Prompt Engineering:** Uses system prompts, facts, and rules to control chatbot responses.
- **Message Classification:** Classifies customer queries into ORDER, PRICE, DELIVERY, and OTHER.
- **Order Information Extraction:** Extracts customer name, item, quantity, order date, and eggless preference.
- **JSON Output:** Converts customer order information into structured JSON data.
- **Conversation Memory:** Maintains customer details and previous conversation messages.
- **Recent History Management:** Keeps a limited number of recent conversation turns.
- **Menu Management:** Stores bakery products and their prices using Python dictionaries.
- **Price Calculation:** Calculates total prices for multiple bakery items.
- **AI Customer Support:** Answers questions while following predefined bakery rules.

## 🍰 Bakery Menu

| Item | Price |
|---|---:|
| Plum Cake | ₹500 |
| Chocolate Cake | ₹650 |
| Cupcake | ₹80 |

### Bakery Rules
- Cakes are prepared after receiving orders.
- Orders require 24 hours' advance notice.
- Eggless versions are available for all cakes.
- The chatbot does not invent prices or delivery promises.
- Unknown information is referred to the bakery owner.

## 📂 Project Structure

```text
Sweet-Crumbs/
│
├── Sweet_Crumbs_Day1.ipynb
├── Sweet_Crumbs_Day2.ipynb
└── README.md
```

## 🧪 Experiments Performed

1. Creating system prompts with and without rules.
2. Classifying customer messages using few-shot prompting.
3. Extracting order information from natural language.
4. Converting AI responses into JSON.
5. Maintaining conversation history.
6. Testing chatbot memory with customer details and orders.
7. Limiting conversation history to recent messages.
8. Creating a menu using Python dictionaries.
9. Calculating product prices based on quantity.
10. Integrating bakery facts, rules, and price calculations into the chatbot.

## 📈 Learning Outcomes

- Understanding prompt engineering and few-shot prompting.
- Learning text classification using LLMs.
- Extracting structured information from natural language.
- Working with JSON responses.
- Understanding conversational memory and chat history.
- Using Python dictionaries for data management.
- Implementing functions for price calculation.
- Building more reliable AI assistants using predefined rules.

## 🚀 Future Improvements

- Add a complete order-booking system.
- Store orders in a database.
- Build a web-based chatbot interface.
- Add customer order tracking.
- Integrate payment functionality.
- Improve memory to store customer details across sessions.

## 👨‍💻 Project Information

**Project:** Sweet Crumbs – AI Bakery Assistant  
**Day:** Day 2  
**Development Environment:** Google Colab  
**LLM:** GPT-OSS 120B via Groq  
**Framework:** LangChain

---

*Building a smarter bakery assistant through prompt engineering, structured data extraction, conversational memory, and Python-based business logic.*
