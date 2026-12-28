# Michael

A voice assistant for Windows. It opens and closes apps, controls volume and
brightness, finds files, searches the web and answers questions.

## API keys

Michael reads its keys from a `.env` file in the project folder.

| Variable | Required | Used for |
| --- | --- | --- |
| `GROQ_API_KEY` | Yes | Answering questions, summarising web searches and planning multi-step tasks. Michael will not start without it. |
| `WEATHER_API_KEY` | No | Weather, through OpenWeatherMap. |

1. Create a Groq key at <https://console.groq.com/keys>.
2. Copy the example file:

   ```powershell
   Copy-Item .env.example .env
   ```

3. Open `.env` and paste your key after `GROQ_API_KEY=`.

`.env` is ignored by Git, so your keys stay on your PC.

## Run

```powershell
pip install -r requirements.txt
python main.py
```

Then choose a mode: `t` to type, `s` to speak, or `h` to wait for a hotkey
(Ctrl+Shift+M to talk, Ctrl+Shift+Q to quit).
