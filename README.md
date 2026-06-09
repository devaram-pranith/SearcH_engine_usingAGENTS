# 🔎 LangChain Search Agent Chatbot

A Streamlit-based AI chatbot that uses LangChain agents and multiple search tools to answer user queries with real-time information.

## Features

* Conversational AI powered by Groq LLMs
* Web search using DuckDuckGo
* Research paper search using Arxiv
* Knowledge retrieval using Wikipedia
* Streaming responses
* Thought process visualization using StreamlitCallbackHandler
* Interactive chat interface

## Technologies Used

* Python
* Streamlit
* LangChain
* Groq API
* DuckDuckGo Search
* Arxiv API
* Wikipedia API

## Project Structure

```text
.
├── app.py
├── requirements.txt
├── tools_agent.ipynb
├── .gitignore
└── README.md
```

## Installation

### Clone the Repository

```bash
git clone <your-repository-url>
cd <repository-name>
```

### Create Virtual Environment

```bash
python -m venv venv
```

### Activate Environment

Mac/Linux:

```bash
source venv/bin/activate
```

Windows:

```bash
venv\Scripts\activate
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

## Running the Application

```bash
streamlit run app.py
```

The application will open in your browser.

## Usage

1. Launch the application.
2. Enter your Groq API key in the sidebar.
3. Ask any question.
4. The agent will decide whether to use:

   * DuckDuckGo Search
   * Wikipedia
   * Arxiv
5. Receive a response generated using retrieved information.

## Supported Tools

### DuckDuckGo Search

Used for retrieving current information from the web.

### Wikipedia

Used for factual and encyclopedic knowledge.

### Arxiv

Used for searching research papers and academic publications.

## Example Questions

* What is Machine Learning?
* Explain Retrieval-Augmented Generation (RAG).
* Recent developments in Large Language Models.
* Research papers on Computer Vision.
* Who is Alan Turing?

## Environment Variables (Optional)

Create a `.env` file:

```env
GROQ_API_KEY=your_api_key_here
```

## Future Improvements

* Conversation memory
* Multi-agent architecture
* PDF document chat
* RAG integration
* Source citations
* Chat history export

## Author

Pranith

## License

This project is intended for learning and educational purposes.
