# AI Critic: an AI investor that reviews business ideas

A small web app: you describe a business idea, and an AI model answers like an experienced venture investor, with 3 strengths, 3 weaknesses and 3 questions an investor would ask. The goal is honest, specific feedback: no flattery and no unnecessary harshness.

## How it works

The front end (public/index.html) sends the idea to a Node.js + Express API (POST /api/analyze). The server calls an OpenAI-compatible chat model (DeepSeek by default) with a system prompt that defines the investor persona and forces a strict JSON response: strengths, weaknesses and questions. The JSON is parsed and returned to the page.

Answers are in Russian, the language of the target audience. Switching the output language is a one-line change in the system prompt.

## Tech

Node.js, Express, OpenAI SDK (any OpenAI-compatible endpoint), JSON-mode output, plain HTML/JS front end.

## Run locally

```
npm install
LLM_API_KEY=your_key npm start
```

Optional environment variables: LLM_BASE_URL (default https://api.deepseek.com), LLM_MODEL, PORT (default 3000). The API key is read from the environment and is never stored in the code.

Built by Elena Kosheleva with agent-assisted coding.
