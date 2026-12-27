# AI Pitch Roaster 🦈

A Telegram bot that plays a tough investor. You send a voice note (in Arabic) describing your project, it asks one hard question that targets the biggest gaps, then scores your answer.

![Workflow](docs/workflow.png)

## How it works
1. Telegram receives a voice note (or `/pitch` to start a new session).
2. ElevenLabs converts speech to text.
3. An AI agent (model via OpenRouter, with session memory) asks one question.
4. After your answer, it returns a score out of 10, contradictions, gaps and the toughest question.
5. Each attempt is logged to Google Sheets.

## Tech stack
n8n · OpenRouter · ElevenLabs Speech-to-Text · Telegram Bot API · Google Sheets · JavaScript (Code nodes)

## Setup
1. In n8n, import `workflow.json`.
2. Add credentials: Telegram, OpenRouter, Google Sheets, and a Header Auth credential for ElevenLabs (name `xi-api-key`).
3. Replace `YOUR_SPREADSHEET_ID`. The `Sheet1` columns are: date, chat_id, username, score, transcript, contradictions, gaps, toughest_question.
4. Activate the workflow (the Telegram trigger needs a public HTTPS URL).

Full details and test cases: [documentation](docs/documentation.pdf).

▶️ [Watch the demo](https://drive.google.com/file/d/1yLqGkvj6GbVBEZEFep9uVDi8l80zempk/view?usp=drive_link)


**Author:** Adel Shaaban Abdelmohsen
