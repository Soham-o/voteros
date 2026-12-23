# VoterOS

A guided voter-readiness assistant for India, built with Streamlit for a hackathon. Instead of waiting for the right question, it walks you through eligibility, registration, address and ID, and shows what's left.

![VoterOS dashboard with the chat, readiness score and voting journey](docs/dashboard.png)

> **Demo only.** Election phases, dates and waiting times in the app are sample data. For real information, use the Election Commission of India's [voter portal](https://voters.eci.gov.in/).

## Features

- **Readiness score** that rises as you confirm each step, and names the next one
- **Form guidance:** Form 6 (new voter), Form 6A (overseas) or Form 8 (change of address)
- **"What if" scenarios:** a missed deadline, a lost ID, peak hours or a recent move
- **ID checklist** and a walkthrough of the EVM and VVPAT
- **Works without AI:** rules decide every step, and Gemini only rewords the reply

## Design

```mermaid
flowchart LR
    A[User message] --> B[Rule engine]
    B --> C[Progress, forms and scenarios]
    B --> D{Gemini key set?}
    D -->|yes| E[Gemini rewords the guidance]
    D -->|no, or the call fails| F[Rule text shown as is]
```

Because decisions stay in code, a model error can't change the form or progress shown on the dashboard. The wording of a chat reply could still be wrong.

## Run it

```bash
git clone https://github.com/Soham-o/voteros.git
cd voteros
pip install -r requirements.txt
streamlit run main.py
```

Gemini is optional. To turn it on, set `GEMINI_API_KEY` as an environment variable or in `.streamlit/secrets.toml` (git-ignored).

With Docker:

```bash
docker build -t voteros .
docker run -p 8080:8080 -e GEMINI_API_KEY=your_key voteros
```

## Limitations

- Messages are matched by keyword, so unusual phrasing can be misread.
- The crowd curve is generated from a formula, not from polling data.
- It uses the older `google-generativeai` SDK and pins `gemini-1.5-flash`. Both need updating.
- There are no automated tests yet.
