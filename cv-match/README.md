# CV Match

Paste a CV and a job advert to see what matches, what's missing, how to improve the CV and which interview questions to expect.

Built with Python, [Streamlit](https://streamlit.io) and the Claude API.

## How it works

- `app.py` sends the CV and advert to Claude with a fixed set of instructions.
- The instructions tell it to use only what's in the CV, and never to invent experience.
- Without an API key, the app runs in example mode and shows a sample answer.

## Keeping it safe and cheap

- The API key and access code are kept in Streamlit's private settings, not in this code.
- Each visit is limited to 5 checks, with 40 a day in total.
- The app doesn't save CVs or adverts.

## Settings

| Name | What it's for |
|---|---|
| `ANTHROPIC_API_KEY` | Connects the app to Claude |
| `ACCESS_CODE` | Visitors type this in before they can run a check |

## Limits

The AI can make mistakes, so every suggestion needs checking. The app doesn't score people or predict whether they'll get a job.
