# DatabaseAgent_AzureOpenAi

A notebook-based NL2SQL database agent powered by Azure OpenAI. It turns natural-language questions into SQL — and, in one notebook, into pandas code — and runs the result against a local SQLite database or a CSV, using LangChain agents built on `AzureChatOpenAI`.

## Features

- **NL2SQL over SQLite** (`notebooks/langchainSqlite.ipynb`): loads `notebooks/data.csv` (20,780 rows) into `notebooks/test.db` and answers natural-language questions with a LangChain SQL agent (`create_sql_agent` + `SQLDatabaseToolkit`) backed by Azure OpenAI (deployment `gpt-4.1`).
- **Pandas agent over CSV data** (`notebooks/langchain2.ipynb`): answers questions about `data/sample/all-states-history.csv` (20,780 rows) with an agent that runs pandas code via the `python_repl_ast` tool.
- **Direct Azure OpenAI chat** (`notebooks/langchainp.ipynb`): LangChain chat (`HumanMessage` / `AIMessage` / `SystemMessage`) against Azure OpenAI, with credentials loaded from a `.env` file via `load_dotenv()`.
- **Function-calling demo** (`notebooks/functioncall.ipynb`): Azure OpenAI function calling with an example `get_current_weather` tool (deployment `gpt-4.1`, `api_version="2024-12-01-preview"`, temperature 0).
- **Assistants API exploration** (`notebooks/assistantsAPI.ipynb`): code exploring the Azure OpenAI Assistants API with helper functions for state COVID data (`get_positive_cases_for_state_on_date`, `get_hospitalized_increase_for_state_on_date`).

## Tech stack

From `pyproject.toml` and `requirements.txt`:

- Python `>=3.11`
- LangChain (`langchain`, `langchain-community`, `langchain-experimental`) and `langchain-openai`
- OpenAI Python SDK (`openai`)
- SQLAlchemy + SQLite, pandas, pydantic, tabulate
- `python-dotenv` for credentials; Jupyter (`ipykernel`, `IPython`)

## Repository structure

```
DatabaseAgent_AzureOpenAi/
├── data/
│   └── sample/
│       └── all-states-history.csv   # states history data used by langchain2.ipynb
├── notebooks/
│   ├── assistantsAPI.ipynb          # Azure OpenAI Assistants API exploration
│   ├── data.csv                     # source data loaded into test.db (20,780 rows)
│   ├── functioncall.ipynb           # function-calling demo (get_current_weather)
│   ├── langchain2.ipynb             # pandas agent over all-states-history.csv
│   ├── langchainSqlite.ipynb        # LangChain SQL agent over test.db
│   ├── langchainp.ipynb             # direct Azure OpenAI chat via LangChain
│   └── test.db                      # SQLite database built from data.csv
├── .gitignore
├── pyproject.toml
├── requirements.txt
└── uv.lock
```

## Setup

1. Use Python 3.11 or later.
2. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

   The repo also has `pyproject.toml` and `uv.lock`, so `uv sync` works too.
3. Create a `.env` file in the repo root with your Azure OpenAI credentials (names only — never commit real values):

   ```
   AZURE_OPENAI_API_KEY=<your key>
   AZURE_OPENAI_ENDPOINT=<your endpoint>
   ```

   The notebooks read these names with `os.getenv` (and `load_dotenv()` in `langchainp.ipynb`). The notebooks reference an Azure OpenAI deployment named `gpt-4.1`.

## How to run

There is no CLI or script entry point — the project is a set of Jupyter notebooks. Open them in Jupyter (the `ipykernel` dependency provides the kernel) and run the cells. Start with `notebooks/langchainSqlite.ipynb` for the NL2SQL agent, or `notebooks/langchain2.ipynb` for the pandas agent over the states-history CSV.

## Status

Notebook-based project / work in progress. Note that `notebooks/assistantsAPI.ipynb` imports a `Helper` module that is not in this repository, so that notebook's import cell fails with `ModuleNotFoundError` as committed.
