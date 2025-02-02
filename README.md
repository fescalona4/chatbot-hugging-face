# Chatbot with Hugging Face

A conversational chatbot implementation using Hugging Face's Transformers library and the BlenderBot model. This chatbot maintains conversation history to provide context-aware responses.

## Features

- Interactive command-line chatbot interface
- Conversation history tracking for context-aware responses
- Uses Facebook's BlenderBot-400M-distill model
- Automatic model downloading on first run

## Requirements

- Python 3.x
- transformers library
- torch (PyTorch)

## Installation

1. Clone or download this repository

2. Create a virtual environment (recommended):
   ```bash
   python3 -m venv chatbotenv
   ```

3. Activate the virtual environment:
   - On macOS/Linux:
     ```bash
     source chatbotenv/bin/activate
     ```
   - On Windows:
     ```bash
     chatbotenv\Scripts\activate
     ```

4. Install required dependencies:
   ```bash
   pip install transformers torch
   ```

## Usage

1. Make sure your virtual environment is activated

2. Run the chatbot:
   ```bash
   python chatbot.py
   ```

3. Start chatting! Type your message and press Enter. The chatbot will respond based on the conversation history.

4. To exit, press `Ctrl+C`

## How It Works

- The chatbot uses the `facebook/blenderbot-400M-distill` model from Hugging Face
- On first run, the model and tokenizer are automatically downloaded
- The conversation history is maintained throughout the session
- Each user input and bot response is added to the history for context

## Project Structure

```
chatbot-hugging-face/
├── chatbot.py          # Main chatbot script
├── chatbotenv/         # Virtual environment (not tracked in git)
└── README.md          # This file
```

## Model Information

- **Model**: facebook/blenderbot-400M-distill
- **Type**: Sequence-to-sequence language model
- **Size**: 400M parameters (distilled version)

## Notes

- The model will be downloaded automatically on the first run (this may take a few minutes)
- Subsequent runs will use the cached model from your local installation
- The chatbot maintains conversation context within a single session

## License

This project uses the BlenderBot model from Facebook/Meta, which is subject to its own license terms. Please refer to the Hugging Face model card for licensing information.
