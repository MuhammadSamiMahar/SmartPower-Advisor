# ⚡ SmartPower Advisor

An AI assistant that helps Karachi households understand their K-Electric bill, save units and plan a solar system.
Built for **CodeStorm — Hack Day Karachi** (track: *Power at Home*).

## Problem
Slab jumps, protected vs. unprotected limits, peak hours and taxes make electricity bills hard to understand, and choosing a solar size is harder still.

## Features
- 📄 Bill analysis from a photo or PDF (Gemini multimodal)
- 📊 Slab danger zone and practical steps to save units
- ☀️ Solar / UPS size, estimated cost and monthly savings
- 🧮 Calculations run through Gemini code execution
- 🗣️ English, Urdu and Roman Urdu replies
- 💬 Chat history in the sidebar

## Tech stack
Python · Streamlit · Google Gemini API (`google-genai`)

## Project structure
| File | Purpose |
|---|---|
| `app.py` | Streamlit interface |
| `model.py` | Model rules (tariffs, language), Gemini calls, retry and fallback |
| `requirements.txt` | Dependencies |

## Run locally
```bash
pip install -r requirements.txt
mkdir .streamlit
echo 'GEMINI_API_KEY = "your-key"' > .streamlit/secrets.toml
streamlit run app.py
```
Never commit your API key.

## Deploy on Streamlit Community Cloud
Select this repo, set the main file to `app.py`, and add `GEMINI_API_KEY = "your-key"` under Secrets.

## Limitations
- Tariffs and solar prices are estimates; confirm with your bill and an installer.
- Uploaded files are sent to Google Gemini. Hide personal details before uploading.
- Chat history is temporary and resets when the app restarts.
