# Speech to Text

<p align="center">
  <img src="assets/speech-to-text-workflow.svg" alt="Speech recognition workflow" width="100%">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/SpeechRecognition-Google%20API-34A853" alt="SpeechRecognition">
  <img src="https://img.shields.io/badge/Audio-PyAudio-1f6feb" alt="PyAudio">
  <img src="https://img.shields.io/badge/Text%20to%20Speech-gTTS-0F9D58" alt="gTTS">
</p>

A Python project for recording microphone audio, converting speech into text, and generating speech from text. It uses **PyAudio** to capture audio, **SpeechRecognition** with Google's speech recognition service to transcribe it, and **gTTS** for text-to-speech.

## Features

- Record audio from a microphone and save it as a WAV file.
- Transcribe recorded audio with Google's Speech Recognition service.
- Print the recognized text in the terminal.
- Convert text into generated speech with Google Text-to-Speech (gTTS).
- Includes a basic Telegram bot integration scaffold.

## How it works

1. The microphone captures audio through PyAudio.
2. The recording is saved to `output.wav`.
3. SpeechRecognition sends the recording to Google's recognition service.
4. The recognized text is displayed in the terminal.
5. The optional gTTS module can convert text back into speech.

<p align="center">
  <img src="assets/project-modules.svg" alt="Project modules overview" width="100%">
</p>

## Project structure

```text
Speech_to_Text/
├── assets/
│   ├── project-modules.svg
│   └── speech-to-text-workflow.svg
├── bot.py
├── convert.py
├── requirements.txt
└── text_speech.py
```

## Requirements

- Python 3
- A working microphone
- Internet access for Google Speech Recognition and gTTS
- The audio dependencies required by PyAudio for your operating system

## Installation

Clone the repository:

```bash
git clone https://github.com/DavitHarutyunyan147/Speech_to_Text.git
cd Speech_to_Text
```

Install the dependencies:

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

> **Note:** PyAudio may require system-level audio libraries or a platform-specific installation step, depending on your operating system.

## Usage

### Speech to text

Start the recording and transcription script:

```bash
python convert.py
```

The current recording duration is set to **5 seconds** in `convert.py`. The recognized text is printed in the terminal.

### Text to speech

Run:

```bash
python text_speech.py
```

The text-to-speech script uses the recognized text exposed by `convert.py` and generates speech with gTTS. The default language is English.

### Telegram bot

The `bot.py` file contains a basic Telegram bot scaffold. Before using it, replace the placeholder bot token and chat ID with your own values. Never commit real bot tokens or other secrets to GitHub.

## Main technologies

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| PyAudio | Microphone audio recording |
| SpeechRecognition | Speech recognition interface |
| Google Speech Recognition | Online speech-to-text service |
| gTTS | Text-to-speech generation |
| PyTelegramBotAPI | Telegram bot integration |

## Notes

- Google Speech Recognition and gTTS require an internet connection.
- Recognition accuracy depends on audio quality, language, pronunciation, and background noise.
- The Telegram integration is a basic scaffold and requires configuration before use.

## Author

**Davit Harutyunyan**

---

<p align="center">
  Made with Python
</p>
