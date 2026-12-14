# Gemini Code Assistant

A command-line tool that sends a JavaScript file and your question to Google Gemini, which explains errors and suggests fixes.

## Why

An experiment in calling a language model from the command line to help debug code.

## Features

- Reads any code file you pass in
- Reports whether there is an error and how to fix it
- Answers a follow-up question about the code

## How it works

1. The script reads the file and your question.
2. It builds a prompt and sends it to Gemini.
3. The answer prints in the terminal.

## Tech stack

Node.js · Google Generative AI SDK (`gemini-1.5-flash`)

## Getting started

```bash
git clone https://github.com/BMHDI/Gemini1.5Flash.git
cd Gemini1.5Flash
npm init -y
npm pkg set type=module
npm install @google/generative-ai dotenv
echo "VITE_GOOGLE_AI_API_KEY=your-key" > .env
node assistant.js sampleCode.js "Why does this fail?"
```

Gemini 1.5 models have been retired by Google, so update the model name in `assistant.js` before running.

## Credits

Based on an AI coding assistant tutorial by Elvin Limpin. MIT License, see [LICENSE](LICENSE).
