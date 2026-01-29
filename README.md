# CSV AI Analyzer

A simple Streamlit app that allows you to upload a CSV file and ask natural language questions about your data using an LLM-powered Pandas agent.

---

## Features

- Upload and analyze CSV files
- Ask questions in plain English
- Uses LangChain’s Pandas DataFrame agent
- Powered by OpenAI
- Lightweight and easy to run

---

## Tech Stack

- Python
- Streamlit
- LangChain
- OpenAI
- Pandas

---

## How It Works

1. Upload a CSV file.
2. Enter a question about the data.
3. The app uses a LangChain agent to interpret the query.
4. The AI analyzes the dataframe and returns an answer.

---

## Setup

Install dependencies:

```bash
pip install streamlit langchain langchain-openai pandas python-dotenv
```

Create a .env file and add your OpenAI API key:

```bash
OPENAI_API_KEY=your_api_key_here
```

Run the app:

```bash
streamlit run app.py
```

## Example Queries
“What is the average value in column A?” <br>
“Which row has the highest sales?” <br>
“Summarize this dataset”

## License
Open-source and free to use for learning and experimentation.