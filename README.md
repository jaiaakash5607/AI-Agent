# AI Research Assistant

A command-line research assistant built with LangChain and Google Gemini. You ask a question, and it can look things up with DuckDuckGo and Wikipedia before returning a structured answer.

**Status:** in progress.

## Output format

| Field | Contents |
|---|---|
| `topic` | What was researched |
| `summary` | The answer |
| `sources` | Where the information came from |
| `tools_used` | Which tools the agent called |

The format is defined with a Pydantic model.

## Setup

```bash
pip install python-dotenv pydantic langchain langchain-classic langchain-community langchain-google-genai langchain-openai langchain-anthropic ddgs wikipedia
```

Create a `.env` file (never commit it):

```
GOOGLE_API_KEY=your_key_here
```

```bash
python main.py
```

## Files

- `main.py`: model, prompt, agent and output parsing
- `tools.py`: DuckDuckGo search and Wikipedia tools

## Next steps

- Test on a set of questions and record how often answers and sources are correct
- Return longer Wikipedia extracts (currently limited to 100 characters)
