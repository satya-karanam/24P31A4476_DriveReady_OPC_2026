# 🍰 Sweet Crumbs – AI Bakery Assistant

## 📌 Project Overview
Sweet Crumbs is an AI-powered assistant designed for a home bakery. It helps customers get information about available cakes, prices, eggless options, and order requirements through natural language conversations.

This project explores how Large Language Models (LLMs) can be integrated into a bakery customer-support system using LangChain and Groq.

## 🎯 Objectives
- Build an AI assistant for a home bakery.
- Understand LLM integration using LangChain and Groq.
- Implement prompt engineering and custom system instructions.
- Explore temperature settings and response variations.
- Understand conversation history and context handling.
- Compare token usage for English and Telugu prompts.

## 🛠️ Technologies Used
- Python
- LangChain
- Groq API
- OpenAI GPT-OSS 120B model
- Google Colab

## ✨ Features
- **AI Customer Support:** Answers customer questions about bakery products.
- **Cake Information:** Provides details about available cakes.
- **Price Information:** Answers questions using predefined bakery prices.
- **Eggless Options:** Provides information about eggless cakes.
- **Order Guidelines:** Informs customers about the 24-hour advance-order requirement.
- **Prompt Engineering:** Uses custom system prompts to control AI responses.
- **Conversation Context:** Experiments with maintaining conversation history.
- **Multilingual Testing:** Compares English and Telugu prompt token usage.
- **Temperature Experimentation:** Tests different temperature values to observe response variations.

## 🍰 Bakery Information

| Product | Price |
|---|---:|
| Plum Cake | ₹500 |
| Chocolate Cake | ₹650 |
| Cupcake | ₹80 |

Additional information:
- All cakes are baked after receiving orders.
- Orders require 24 hours' advance notice.
- Eggless versions are available for all cakes.

## 📂 Project Structure

```text
Sweet-Crumbs/
│
├── Sweet_Crumbs_Day1.ipynb
└── README.md
```

## ⚙️ Installation and Setup

1. Install the required library:

```bash
pip install langchain-groq
```

2. Obtain a Groq API key from:

https://console.groq.com/

3. Store your API key securely in Google Colab Secrets with the name:

```text
GROQ_API_KEY
```

4. Import the required library:

```python
from langchain_groq import ChatGroq
```

5. Initialize the Groq model and execute the notebook cells.

## 🧪 Experiments Performed

1. Groq LLM initialization using LangChain.
2. Creating a custom AI assistant using system prompts.
3. Testing customer questions about bakery products.
4. Comparing different temperature settings (0, 0.2 and 1.2).
5. Testing responses with and without predefined facts.
6. Understanding conversation history and context.
7. Comparing English and Telugu token usage.
8. Testing multiple customer queries using custom prompts.

## 📈 Learning Outcomes

- Understanding Large Language Models (LLMs).
- Learning LangChain integration with Groq.
- Understanding system prompts and prompt engineering.
- Exploring temperature and response generation.
- Understanding conversation context and token usage.
- Building a foundation for AI-powered customer-support applications.

## 🚀 Future Improvements

- Develop a simple chatbot interface.
- Add more bakery products and customization options.
- Integrate order placement functionality.
- Add multilingual customer support.
- Explore database integration for managing customer orders.

## 👨‍💻 Project Information

**Project:** Sweet Crumbs – AI Bakery Assistant  
**Day:** Day 1  
**Development Environment:** Google Colab  
**Model:** GPT-OSS 120B via Groq  
**Framework:** LangChain

---

*Sweet Crumbs combines AI and customer support to make bakery interactions smarter, simpler, and more convenient.*
