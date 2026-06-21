# Agent AI

A small Python project for experimenting with LangChain agent patterns, model integrations, tools, messages, structured output, and middleware.

## Project Structure

```text
.
|-- main.py
|-- pyproject.toml
|-- requirement.txt
`-- updatedlangchain/
    |-- 2-modelintegration.ipynb
    |-- 3-tools.ipynb
    |-- 4-messages.ipynb
    |-- 5-structuredoutput.ipynb
    |-- 6-middleware.ipynb
    `-- new langchain.ipynb
```

## Requirements

- Python 3.14 or newer
- API keys for whichever model providers you use in the notebooks, such as OpenAI, Groq, Google Gemini, or Vertex AI

## Setup

Create and activate a virtual environment:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

Install dependencies:

```powershell
pip install -r requirement.txt
```

If you use `uv`, you can install from `pyproject.toml` instead:

```powershell
uv sync
```

## Environment Variables

Create a `.env` file in the project root and add the keys needed for your selected provider:

```env
OPENAI_API_KEY=your_openai_key
GROQ_API_KEY=your_groq_key
GOOGLE_API_KEY=your_google_key
```

Only include the keys you actually need. The `.env` file should stay local and should not be committed.

## Run

Run the sample Python entry point:

```powershell
python main.py
```

Open the notebooks in `updatedlangchain/` to explore the LangChain examples:

```powershell
jupyter notebook updatedlangchain
```

## Notes

- `requirement.txt` contains the basic package list.
- `pyproject.toml` contains the project metadata and pinned dependency ranges.
- `uv.lock` is included for reproducible installs when using `uv`.
