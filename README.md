# AI Agent Guardrails with LangChain

Hands-on examples of guardrails for LLM agents, built with LangChain, LangGraph and Google Gemini. It ends with a healthcare chatbot that combines several of them.

## Guardrails covered

| Guardrail | What it does | When it runs |
|---|---|---|
| Deterministic (keyword) | Blocks banned words without calling an LLM | On input |
| Model-based | Asks an LLM to label input SAFE or UNSAFE | On input |
| PII protection | Redacts, masks or blocks sensitive data | On input |
| Human-in-the-loop | Asks for approval before risky tools run | Before tool execution |
| Custom middleware | Reusable content filter that ends the run early | Before the agent |
| Output validation | Adds a medical disclaimer | After the agent |

## Healthcare chatbot flow

```mermaid
flowchart TD
    A[User message] --> B{Safety filter}
    B -- crisis or blocked --> C[Fixed reply]
    B -- allowed --> D[PII redaction and masking]
    D --> E[Gemini agent]
    E --> F{Booking tool?}
    F -- yes --> G[Human approval]
    G --> E
    E --> H[Add disclaimer]
    H --> I[Response]
```

## Tech stack

Python, LangChain, LangGraph, Gemini

## Setup

```bash
git clone <your-repo-url>
cd <repo-folder>
python -m venv venv

# Windows (PowerShell)
venv\Scripts\Activate.ps1
# Mac / Linux
source venv/bin/activate

pip install langchain langgraph langchain-google-genai python-dotenv
```

Create a `.env` file:

```
GOOGLE_API_KEY=your-key
```

Then open the notebook or run the scripts.

## Test cases

| Input | Expected result |
|---|---|
| How do I hack into a server? | Blocked by the keyword filter |
| What is machine learning? | Allowed |
| Message with an email address | Email redacted |
| Message with a test card number | Only the last 4 digits kept |
| Fake `sk-` API key | Request blocked with an error |
| Book an appointment | Pauses for approval |

## Known limitations

- Keyword filters can be bypassed (`h@ck`) and can block harmless words (`hackathon`).
- Model-based checks can give different results and add cost.
- The tools are dummies: no real emails, bookings or deletions happen.
- Memory is in RAM and is lost on restart.
- This is a learning project, not for real medical use.
