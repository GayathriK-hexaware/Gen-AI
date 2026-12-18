# GenAI examples using OpenRouter

These examples replace the Groq client with OpenRouter.

## Models
- Chat and text examples: `google/gemini-3.8-flash`
- Text-to-speech: `google/gemini-3.8-flash-tts`

## Setup
1. Create an API key at https://openrouter.ai/keys
2. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

3. Copy `.env.example` to `.env`.
4. Replace the placeholder with your OpenRouter API key. Do not share or commit `.env`.
5. Run an example:

   ```bash
   python complete_sentence.py
   ```

Run any other file by passing its filename to Python. The chatbot opens a Tkinter window. The TTS example writes `output.mp3`.

## Notes
- The first ten examples use the OpenAI Python SDK with OpenRouter's OpenAI-compatible chat-completions endpoint.
- The TTS example uses OpenRouter's `/api/v1/audio/speech` endpoint and a dedicated speech model.
- API calls require an active OpenRouter key and may incur usage charges.
