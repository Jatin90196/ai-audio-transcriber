# AI Audio Transcriber

An AI-powered web application that converts speech from audio files into text.

Users can upload an audio file and the system will process it using an AI speech-to-text model to generate a transcript.

---

## Features

* Upload audio files (MP3, WAV, M4A)
* AI-based speech-to-text transcription
* Full-stack architecture
* REST API integration
* Modern frontend interface

---

## Tech Stack

### Backend

* Java
* Spring Boot
* OpenAI Whisper API
* Maven

### Frontend

* React
* Vite
* Axios

### Tools

* Git
* GitHub

---

## Project Structure

```
ai-audio-transcriber
│
├── backend
│   └── Spring Boot Application
│
├── frontend
│   └── React Application
│
└── README.md
```

---

## How It Works

1. User uploads an audio file.
2. The backend receives the file through a REST API.
3. The file is processed by an AI speech recognition model.
4. The generated text transcript is returned to the frontend.

---

## Getting Started

### Clone the repository

```
git clone https://github.com/Jatin90196/ai-audio-transcriber.git
```

### Run Backend

```
cd backend
mvn spring-boot:run
```

### Run Frontend

```
cd frontend
npm install
npm run dev
```

---

## Future Improvements

* Save transcripts in a database
* Support long audio files
* Add authentication
* Export transcripts as PDF or text
* Deploy the application

---

## Author

Jatin Kumar
B.Tech – Mathematics and Computing
Netaji Subhas University of Technology
