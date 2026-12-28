# LEXI: Image Q&A Chatbot

LEXI lets you upload an image and ask questions about it in plain language. The
repo also contains a companion tool that pulls the text and visual elements out
of an image and exports them as an HTML page.

Built by a team of five as a hackathon prototype.

## What's inside

| Folder | App | What it does |
|---|---|---|
| `Backend/` | **Lexi chatbot** (Streamlit) | Upload a JPG/PNG, ask a question, get an answer from a vision-capable LLM API. The image is hosted on Imgur so the API can read it. |
| `Text-Extractor/` | **Text & visual element extractor** (Streamlit) | Extracts text with Tesseract OCR, finds visual elements with OpenCV contour detection, shows both, and offers them as a downloadable HTML file. |
| `landing-page/` | **Landing page** (React, Vite, Tailwind CSS) | Marketing page for Lexi, built on the open-source HooBank template by JS Mastery. |

`Backend/tools.py` wraps image captioning and object detection as LangChain tools,
and `Backend/functions.py` has local Hugging Face alternatives (BLIP captioning,
DETR object detection). Both are prototypes and are not wired into the chatbot.

## Tech stack

Python · Streamlit · LangChain · Tesseract OCR (pytesseract) · OpenCV ·
Hugging Face Transformers (BLIP, DETR) · Pillow · Imgur API · RapidAPI
· React, Vite and Tailwind CSS (landing page)

## Running the Lexi chatbot

1. Get a RapidAPI key with access to the Copilot API (`copilot5.p.rapidapi.com`)
   and an Imgur API client ID.
2. Install and run, from inside `Backend/` (the app loads `alien.png` from the
   current folder):

   ```bash
   cd Backend
   pip install -r requirements.txt
   export RAPIDAPI_KEY=your_rapidapi_key
   export IMGUR_CLIENT_ID=your_imgur_client_id
   streamlit run main.py
   ```

   On Windows PowerShell use `$env:RAPIDAPI_KEY="..."` instead of `export`.

The app stops with a clear message if either variable is missing. Never commit keys
to the repo.

## Running the text extractor

1. Install the Tesseract OCR engine:
   - macOS: `brew install tesseract`
   - Ubuntu/Debian: `sudo apt install tesseract-ocr`
   - Windows: the [UB Mannheim installer](https://github.com/UB-Mannheim/tesseract/wiki)
2. Install and run:

   ```bash
   cd Text-Extractor
   pip install -r requirements.txt
   streamlit run app.py
   ```

If Tesseract isn't on your `PATH`, point to it with `TESSERACT_CMD`, for example
`export TESSERACT_CMD=/opt/homebrew/bin/tesseract`. On Windows the default install
location is picked up automatically.

## Trying the local models

```bash
cd Backend
python functions.py path/to/image.jpg
```

This prints a BLIP caption and the DETR detections (confidence above 0.9) for the
image. The models download on first run.
