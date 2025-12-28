# Speech Recognition Pipeline

An end-to-end Python project that demonstrates a speech recognition pipeline by converting audio into text using Google Speech Recognition and generating spoken responses using Google Text-to-Speech (gTTS).

---

## 📌 Project Overview

This project takes an audio file as input, processes it to recognize spoken words, and then converts the recognized text back into speech. It showcases the complete workflow of:

- Audio preprocessing
- Speech-to-text conversion
- Text-to-speech synthesis

The project is implemented in Python using popular speech and audio processing libraries.

---

## 🛠️ Tech Stack

- **Python**
- **SpeechRecognition** – Speech-to-text conversion using Google Speech Recognition API
- **gTTS (Google Text-to-Speech)** – Text-to-speech synthesis
- **pydub** – Audio format conversion (MP3 to WAV)
- **Google Colab** – Development and execution environment

---

## 📂 Project Workflow

1. Input audio file in **MP3 format**
2. Convert MP3 audio to **WAV format** using `pydub`
3. Process WAV audio using **Google Speech Recognition** to extract text
4. Generate spoken output from the recognized text using **gTTS**
5. Play the generated response audio

---

## ▶️ How to Run the Project

### 1. Install dependencies
```bash
pip install SpeechRecognition gTTS pydub

