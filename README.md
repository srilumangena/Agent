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

## Configuration

Replace the placeholders before running:

| Setting | Where | Description |
|---|---|---|
| `secret` / `key` / `scope` | Secrets cell | Databricks secret names for the API key and client ID |
| `file_path` | PDF cell | Path to the source PDF |
| `output_json_path` | PDF cell | Where the extracted PDF JSON is written |
| CSV path | CSV cell | Source CSV and its JSON Lines output path |
| JSON path | Data-extract cells | The JSON Lines file to load as context |
| `additional_context` | Prompt cell | Subject, purpose and instructions for the bot |
| `max_runtime` | Chat loop | Maximum session length in seconds (default `600`) |
| `max_inactivity` | Chat loop | Seconds of idle time before the session ends (default `600`) |
| `model`, `temperature` | LLM cell | Model and sampling settings |

## Usage

1. Fill in the placeholders above.
2. Run the notebook cells top to bottom.
3. In the last cell, type a question at the `user :` prompt, for example: *"Which files were delivered late this week?"*
4. Submit an empty line to end the conversation.

## Known issues

The notebook has several typos and bugs that will stop it from running as written:

| Cell | Problem | Fix |
|---|---|---|
| LLM import | `MesssageRole` | `MessageRole` |
| `chat_with_assistant` | `messae['content']` and `chat_messages` | `message['content']` and `chat_message` (use one name for the list) |
| PDF cell | `json.dumps(pdf_data, index=4)` | `indent=4` |
| CSV cell | `pd` is never imported | Add `import pandas as pd` |
| JSON context | `row.items() + "\n"` | Build the string, then add `"\n"`, e.g. `", ".join(...) + "\n"` |
| JSON loader | `json_data_ola_append(...)` | `json_data_ola.append(...)` |
| Timeout helper | `none` | `None` |
| Chat loop | `current_time = start_time > max_runtime` | `current_time - start_time > max_runtime` |
| Chat loop | `max_inactivity` is used but `max_interactivity` is defined | Use the same name in both places |
| Chat loop | `{"content": "prompt"}` sends the literal word "prompt" | `{"content": prompt}` |
| Chat loop | `last_activity_time` is set but never checked | Remove it or use it for the inactivity check |
| Timeout helper | The input thread keeps running after a timeout | Mark it as a daemon thread or switch to a different input approach |

## Limitations

- The whole PDF and data extract are placed in a single system prompt, so large inputs can exceed the model's context window. The commented-out `tiktoken` snippet can be used to count tokens first.
- `llm.chat` is called with all messages each turn, so cost and latency grow as the conversation gets longer.
- The `input()`-based chat loop is meant for notebooks and is not a production interface.
- Answers rely only on the supplied context, so the quality of `additional_context` strongly affects the results.

## Security

- Never hard-code API keys or client IDs; keep them in Databricks secrets.
- Check the PDF and data extracts for sensitive information before sending them to an external LLM.
