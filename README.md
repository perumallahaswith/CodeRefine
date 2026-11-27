# CodeRefine

An AI-assisted code review and learning workspace built with Python, Streamlit, SQLite, and the Groq API. CodeRefine provides a single interface for exploring code quality, suggested rewrites, explanations, programming challenges, and review history.

> This is a personal project and learning prototype. AI-generated reviews, security findings, complexity estimates, and rewritten code may be incorrect; verify them before use.

## What you can explore

- **Code review and rewriting:** request AI-generated feedback on code quality, potential bugs, security, and performance, then explore suggested rewrites.
- **Explain and translate:** request explanations or translate code between supported languages.
- **Practice:** generate programming challenges, receive AI feedback, and use an interview-style question flow.
- **Review history and snippets:** keep review results, saved snippets, and basic usage statistics in a local SQLite database.
- **Personalize the workspace:** choose a theme and accent color.

The AI features use Groq and require an API key. Code and context submitted to those features are sent to Groq for processing, so avoid submitting credentials, confidential source code, or sensitive data. Some model features may depend on provider availability and model access.

## How it fits together

```text
Streamlit UI (app.py)
   ├── AI requests → Groq API (ai_engine.py)
   └── Users, history and snippets → local SQLite (database.py)
```

## Run locally

Requirements: Python 3 and a Groq API key for AI features.

```bash
git clone https://github.com/perumallahaswith/CodeRefine.git
cd CodeRefine
python -m venv .venv
```

Activate the environment (`.venv\Scripts\Activate.ps1` in Windows PowerShell, or `source .venv/bin/activate` on macOS/Linux), then install dependencies:

```bash
python -m pip install streamlit groq python-dotenv pandas
```

Set `GROQ_API_KEY` in your environment, or create a local `.env` file containing `GROQ_API_KEY=your_key_here`. Never commit the real key. Then start the application:

```bash
python -m streamlit run app.py
```

The app creates `coderefine.db` beside the source files. Keep that database private: it can contain account details, submitted code, snippets, and review history.

## Project files

| File | Purpose |
| --- | --- |
| `app.py` | Streamlit interface and application flow |
| `ai_engine.py` | Groq prompts and AI response handling |
| `database.py` | Local SQLite users, snippets, and history |

## Current limitations

- This is an AI-assisted workflow; it is not a deterministic static analyzer or a replacement for tests and security review.
- The current local authentication uses unsalted SHA-256 password hashes and is **not suitable for a public or production deployment**. Do not reuse a real password.
- Generated code is not automatically proven safe or correct. Review and test all output.
- No automated test suite or CI configuration is currently included.

## Author

Haswith Perumalla
