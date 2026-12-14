# File Delivery Monitoring Chatbot

A Databricks notebook that runs a command-line chatbot on top of GPT-4o. The bot answers questions from business owners about **deliveries status**, using PDF documentation and tabular data extracts as context.

## How it works

1. **Setup**: installs the required packages and restarts the Python kernel.
2. **Authentication**: reads the OpenAI credentials from Databricks secrets and wraps them in a `DynamicAPIKey`, so no static key is stored in the notebook.
3. **LLM client**: creates a GPT-4o client through the internal `aa_llm_utils` wrapper (`temperature=0.1`, `timeout=900s`).
4. **Context building**
   - **PDF**: text is extracted page by page with PyPDF2 and saved as JSON (`page_number`, `text`).
   - **CSV**: loaded into a pandas DataFrame and exported as JSON Lines.
   - **JSON Lines**: each row is flattened into a `key: value, key: value` line.
   - **Prompt template**: `additional_context` holds the subject and purpose of the interaction, so you can tailor the bot to your use case.
   - Everything is concatenated into one string: `additional_context + json_context + pdf_json`.
5. **Chat loop**: the combined context is sent as the system message, then the user and assistant turns are appended to `messages` on every round.
6. **Session limits**: the loop ends on an empty input, after a maximum runtime, or after a period of inactivity (the timeout is implemented with a background input thread).

## Requirements

- Databricks notebook environment (uses `dbutils`)
- Python 3
- Packages:
  - `aa_llm_utils==0.3.20`
  - `langchain_openai`
  - `llama-index-llms-openai`
  - `llama-index-embeddings-openai`
  - `PyPDF2`
  - `pandas`
- Access to the secret scope that holds the OpenAI key and client ID



## Security

- Never hard-code API keys or client IDs; keep them in Databricks secrets.
- Check the PDF and data extracts for sensitive information before sending them to an external LLM.
