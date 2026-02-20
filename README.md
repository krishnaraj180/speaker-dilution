# 🎙️ Speaker Diarization using Hugging Face, Groq & Google Colab

An AI-powered **Speaker Diarization System** that identifies **“who spoke when”** in an audio file.  
This project uses **Hugging Face models**, **Groq high-speed inference**, and runs seamlessly on **Google Colab**.

## 🚀 Features

- 🎧 Audio file upload (WAV / MP3)
- 🗣️ Speaker segmentation (who spoke when)
- 🔊 Multi-speaker detection
- 🧠 Hugging Face pretrained diarization models
- ⚡ Fast inference using Groq API
- ☁️ Easy execution in Google Colab
- 📜 Optional transcription + speaker labeling


## 🏗️ System Architecture

  Audio Input
   ↓
  Preprocessing (Mono, 16kHz)
   ↓
  Speaker Diarization Model (Hugging Face)
   ↓
  Optional Transcription (LLM / ASR)
   ↓
  Speaker-Labeled Output
  

## 🛠️ Tech Stack

- **Python**
- **Hugging Face Transformers / PyAnnote**
- **Groq API (LLM / Fast inference)**
- **Google Colab**
- **Gradio (Optional UI)**


## ⚙️ How It Works

### 1️⃣ Audio Upload
- Upload an audio file (WAV recommended).
- Convert to mono, 16kHz format.

### 2️⃣ Speaker Diarization
- Use Hugging Face pretrained diarization model.
- Detect speaker segments with timestamps.

### 3️⃣ Optional Transcription
- Use ASR model (Whisper or similar).
- Combine speaker segments with text.

### 4️⃣ Output
- Speaker labels (Speaker 1, Speaker 2, etc.)
- Start and end timestamps
- Transcribed text (optional)

##📊 Example Output

Speaker 1: 00:00 - 00:08
"Hello everyone, welcome to the meeting."

Speaker 2: 00:09 - 00:15
"Thank you for joining today."

##⚠️ Notes

- Best results with clean audio.
- WAV format recommended.
- For production, consider GPU acceleration.

##📜 License

This project is licensed under the MIT License.

👨‍💻 Author

Krishnaraj R
AI & MERN Stack Developer
GitHub: https://github.com/Krishnaraj180
