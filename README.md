# Mental Health Support Chatbot

An NLP-based conversational chatbot that provides mental health support and information. Built with Python, TensorFlow/Keras, NLTK, and Tkinter.

![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)
![TensorFlow](https://img.shields.io/badge/TensorFlow-2.x-orange.svg)
![License](https://img.shields.io/badge/License-MIT-green.svg)

## Features

- **Intent-based conversations** — Classifies user messages into 80+ intent categories
- **Mental health support** — Covers topics like depression, anxiety, stress, and general wellness
- **Desktop GUI** — Clean Tkinter interface with chat history, clear, and save options
- **Special commands** — Web search (`search <query>`), current time (`time`), exit (`exit`/`quit`/`bye`)
- **Crisis awareness** — Provides helpline information for crisis-related queries

## Tech Stack

- **NLP:** NLTK (tokenization, lemmatization), Bag-of-Words
- **ML:** TensorFlow/Keras neural network for intent classification
- **GUI:** Tkinter

## Prerequisites

- Python 3.8 or higher
- [NLTK data](https://www.nltk.org/data.html) (downloaded automatically on first run, or run `python -m nltk.downloader punkt wordnet`)

## Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/YOUR_USERNAME/NLP_bot.git
   cd NLP_bot
   ```

2. **Create a virtual environment** (recommended)
   ```bash
   python -m venv venv
   venv\Scripts\activate
   ```

3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

4. **Download NLTK data** (if not already present)
   ```bash
   python -m nltk.downloader punkt wordnet
   ```

5. **Train the model** (generates `chatbot_model.h5`, `words.pkl`, `classes.pkl`)
   ```bash
   python app.py
   ```
   Training takes a few minutes and runs for 250 epochs.

6. **Run the chatbot**
   ```bash
   python gui1.py
   ```

## Usage

- Type your message and press Enter or click Send
- Use `search <query>` to open a web search
- Use `time` to get the current time
- Use `exit`, `quit`, or `bye` to end the conversation
- Use **Clear Chat** to reset the conversation
- Use **Save Chat** to export the conversation to a text file

## Project Structure

```
NLP_bot/
├── app.py           # Model training script
├── gui1.py          # Chatbot GUI application
├── intents.json     # Training data (patterns & responses)
├── requirements.txt
└── README.md
```

After training, the following files are generated:
- `chatbot_model.h5` — Trained Keras model
- `words.pkl`       — Vocabulary
- `classes.pkl`     — Intent classes

## Disclaimer

This chatbot is for educational and informational purposes only. It is **not** a substitute for professional mental health care. If you or someone you know is in crisis, please contact a mental health professional or crisis helpline.

## License

MIT License
