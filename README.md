<p align="center">
  <img src="assets/banner.svg" alt="Stock Market Data Summarizer: a terminal prompt alongside a rising price chart" width="900">
</p>

# Stock Market Data Summarizer

**Ask about a stock in everyday language. Get a readable summary of recent closing prices.**

Stock Market Data Summarizer is a command-line prototype created for MDST's LLM Augmentation project. It is meant for students and people new to investing who may find financial sites, charts, and terminology overwhelming. Instead of searching through a price table, a user enters a stock ticker and a question; the program retrieves daily prices and asks an LLM to summarize relevant closing-price records in plain language.

> **Project status:** The repository contains a CLI prototype in `main2.py`. A Streamlit chatbot was the original interface goal, but it was not completed.

## Contents

- [Quickstart](#quickstart)
- [Features](#features)
- [Example session](#example-session)
- [How it works](#how-it-works)
- [FAQ](#faq)
- [Credits](#credits)

## Quickstart

You will need Git, Python 3 with pip and virtual-environment support, an [Alpha Vantage API key](https://www.alphavantage.co/support/#api-key), an [OpenAI API key](https://platform.openai.com/api-keys), and a reachable TLS-enabled MongoDB deployment (such as MongoDB Atlas). API access and database availability are required for a live run. The code calls the legacy models `text-embedding-ada-002` and `gpt-3.5-turbo`; your account must support them, or the code will need updating. Requests may incur provider charges.

1. **Get the code and install dependencies.**

   ```bash
   git clone https://github.com/asawicke/llm-augmentation.git
   cd llm-augmentation
   python3 -m venv .venv
   source .venv/bin/activate
   python -m pip install -r requirements.txt
   ```

   On Windows Command Prompt, use `python` instead of `python3` and activate with `.venv\Scripts\activate.bat`. On PowerShell, activate with `.\.venv\Scripts\Activate.ps1`.

2. **Create a `.env` file in the repository root.** Name the file exactly `.env` (including the leading dot), not `.env.txt`, and replace the sample values with your own credentials. The included `.gitignore` excludes `.env` and your virtual environment from Git. If credentials were already committed, ignoring the file will not remove them from history.

   ```dotenv
   OPENAI_API_KEY=your_openai_api_key
   ALPHA_VANTAGE_API_KEY=your_alpha_vantage_api_key
   MONGO_URI=your_tls_enabled_mongodb_connection_string
   ```

3. **Start the CLI.**

   ```bash
   python main2.py
   ```

   Type a question, then a ticker such as `AAPL`. Enter `exit` at the question prompt to quit. Run `main2.py`; `main.py` is a separate experiment and is not this tool's entry point.

## Features

| Feature | What you can do | What to expect |
| --- | --- | --- |
| Daily stock prices | Enter a ticker such as `AAPL` or `MSFT`. | The program requests daily price records, rather than a live quote. |
| Saved price history | Ask another question about the same ticker. | Records are updated in MongoDB, although each question still makes a new data request. |
| Question-based selection | Ask “What do the recent closing prices show?” | The program selects related closing-price statements from the last 30 calendar days. |
| Plain-language summaries | Read the response under `Summary:`. | The model describes the selected records in everyday language; verify any numbers or conclusions. |

The current prototype handles **one ticker per question**. It does not retrieve news, explain why a price changed, compare companies in one request, or place trades.

## Example session

The interface is a small terminal loop: ask a question, provide a ticker, read the summary, and repeat.

```text
--- Stock Market Data Summarizer ---
Enter your query (or 'exit' to quit): How has AAPL closed recently?
Enter the stock ticker symbol (e.g., AAPL): AAPL

Summary:
[A generated summary of relevant recent closing-price records]
```

Your result depends on the available records and which statements pass the relevance filter. Here is a concrete example of what a price summary can communicate.

### What a useful answer looks like

**Question:** “Summarize AAPL's recent closing prices in simple terms.”

Suppose the selected context contains these **fictional teaching values**, rather than actual market prices:

| Date | Closing price |
| --- | --- |
| September 15, 2026 | $230.00 |
| September 16, 2026 | $232.00 |
| September 17, 2026 | $231.00 |

An illustrative answer would be:

> Across these three records, AAPL closed at $230, $232, and $231. The closing price rose and then fell, ending $1 above the first listed close.

This gives a reader a short description of the supplied records without making them interpret a table first. It does **not** explain why the price moved or predict what happens next. These dates and values illustrate the format; they are not a captured run, and the script does not guarantee that it will select every date or calculate changes correctly.

### Try another question

At the next question prompt, try:

```text
Enter your query (or 'exit' to quit): Describe the recent closing prices for MSFT in simple terms.
Enter the stock ticker symbol (e.g., AAPL): MSFT
```

Look for dates and closing prices in the response. Check those figures against the source records. Asking about a specific date does not change the fixed 30-day search window or guarantee that date will be selected.

### End the session

Enter `exit` at the **question prompt**, rather than at the ticker prompt:

```text
Enter your query (or 'exit' to quit): exit
```

## How it works

### System components

The numbered steps run in [`main2.py`](main2.py). Each arrow shows a call the Python script makes to an external service. For example, Python fetches prices from Alpha Vantage and writes them to MongoDB.

```mermaid
flowchart LR
    accTitle: Stock summarizer components
    accDescr: The Python CLI fetches prices from Alpha Vantage, stores and reads records in MongoDB, uses OpenAI embeddings to compare the question with the closing prices, and sends the selected prices to OpenAI for a summary.
    subgraph cli["Python CLI (main2.py)"]
        load["1. Refresh price history"]
        select["2. Select relevant closes"]
        answer["3. Request a summary"]
    end
    api["Alpha Vantage<br/>Daily prices"]
    db[("MongoDB<br/>Stock records")]
    embed["OpenAI<br/>Embeddings"]
    chat["OpenAI<br/>Chat completions"]

    load -->|Fetch daily records| api
    load -->|Upsert by ticker and date| db
    select -->|Read last 30 calendar days| db
    select -->|Embed question and closing prices| embed
    answer -->|Send question and selected closes| chat

    classDef step fill:#e1f0eb,stroke:#427363,color:#183b31
    classDef remote fill:#e8eef9,stroke:#566e98,color:#20334f
    class load,select,answer step
    class api,db,embed,chat remote
```

To decide which prices to send to the chat model, Python turns each closing price into a dated sentence. It compares the embedding of each sentence with the embedding of the question and keeps sentences with a **cosine similarity above 0.8**. Even if none qualify, the script still asks the model for a summary. Check the dates and prices when you read the answer.

### A terminal session

Here’s one run from the user’s point of view. After either a summary or an error, you can ask another question. Typing `exit` at any question prompt ends the session before the ticker prompt.

```mermaid
sequenceDiagram
    accTitle: One terminal session
    accDescr: The user enters a question followed by a ticker. The CLI prints a summary or an error, then asks for the next question. Typing exit at a question prompt ends the session.
    actor U as User
    participant C as Python CLI
    C-->>U: Ask for a question or exit
    U->>C: How did AAPL close last week?
    C-->>U: Ask for a stock ticker
    U->>C: AAPL
    alt Processing succeeds
        C-->>U: Print the summary
    else Processing raises an error
        C-->>U: Print the error
    end
    C-->>U: Ask for the next question or exit
    U->>C: exit
    Note over U,C: Session ends
```

## FAQ

**Do I need to know finance to use this?**  
No. Enter a question in everyday language and the company's stock ticker, which is its short market identifier. For example, Apple's ticker is `AAPL`. You will still need to complete the Python and account setup above.

**Does this show the price right now?**  
No. It uses daily price records and summarizes selected closing prices from the last 30 calendar days. Weekends and market holidays may have no records.

**Can I ask why a stock went up or whether I should buy it?**  
The prototype only supplies closing-price records to the model. Those records cannot explain the reasons for a change or establish whether a stock is a good investment. It does not place trades.

**Why am I seeing an error instead of a summary?**  
Start with these checks:

1. Make sure `.env` contains all three values and that you are running the program from the repository folder.
2. Check that your MongoDB database allows a connection from your computer.
3. Check your API accounts for access or request-limit issues.
4. Confirm the ticker is correct and recent daily records are available.

The terminal prints an `Error:` message when a request fails. Alpha Vantage limit messages may also appear as an error mentioning `Time Series (Daily)`. If you share an error for help, remove credentials and database connection strings first.

**Why is the answer incomplete or unrelated to my question?**  
The program selects price statements based on how closely they match your question. It may select too few records—or none—and the model can still generate a response. Try a general question about recent closing prices and verify the answer against the records.

**Why does setup install an older OpenAI package?**  
The code was written for an older version of the OpenAI Python library. The `openai<1` constraint in `requirements.txt` keeps that interface available. A current API key and access to the models named in `main2.py` are still required; the older package does not guarantee model availability.

**Where is the Streamlit app?**  
A browser-based chatbot was the original goal, but it was not completed. Use the terminal interface by running `python main2.py`.

## Credits

Created for the [Michigan Data Science Team](https://github.com/MichiganDataScienceTeam) LLM Augmentation project by [Ashley Sawicke](https://github.com/asawicke) and [Raymond Xi Cao](https://github.com/Craymond0). Market data comes from [Alpha Vantage](https://www.alphavantage.co/); the summarization and embedding calls use [OpenAI](https://platform.openai.com/).
