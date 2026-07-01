# AI-Powered Q&A Chatbot with Ollama

An intelligent Question-and-Answer chatbot built using **Ollama (Gemma)**, **LangChain**, and **Streamlit**. The application provides real-time answers to user queries using a locally running Large Language Model (LLM) with customizable parameters.

## Features

- Real-time question answering using Ollama LLM
- Interactive Streamlit-based user interface
- Adjustable model settings like temperature and max tokens
- Prompt engineering for improved response quality
- LangChain integration for chaining LLM workflows
- LangSmith tracing for monitoring and debugging
- Local model execution for privacy and faster inference

## Tech Stack

- Python
- Ollama (Gemma)
- LangChain
- Streamlit
- LangSmith

## Project Workflow

1. User enters a question in the Streamlit UI.
2. The query is sent to the Ollama model via LangChain.
3. Prompt templates process the input for better context.
4. The model generates an accurate response.
5. LangSmith tracks and logs the workflow for debugging.

## Installation

Clone the repository:

```bash
git clone https://github.com/yourusername/AI-Enhanced-Q-A-Chatbot-With-Ollama.git
cd AI-Enhanced-Q-A-Chatbot-With-Ollama
