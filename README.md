# Michael — Local AI Voice Assistant

![Michael Preview](Screenshot.png)

A modular local Python voice assistant combining speech input, intent/entity parsing, Groq LLM inference, and desktop automation (local application launcher, file search, and extensible agent modules).

## Architecture
- `main.py` — Application entry point and main assistant loop
- `listen.py` — Speech capture and audio input pipeline
- `intent.py` & `entities.py` — Command intent classification and entity extraction
- `dispatcher.py` & `commands.py` — Action routing and desktop command execution
- `ai.py` & `agent/` — Groq LLM integration and modular agent tools
- `app_search.py` & `file_search.py` — Local desktop app and file search utilities

## Setup & Run Locally
```bash
git clone [https://github.com/BeyonderW/](https://github.com/BeyonderW/)<repo-name>.git
cd <repo-name>
python -m venv venv
# Windows:
venv\Scripts\activate
# macOS/Linux:
source venv/bin/activate
pip install -r requirements.txt
