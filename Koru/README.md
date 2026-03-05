# AI Study Companion

[![Python](https://img.shields.io/badge/Python-3.8%2B-blue)](https://python.org)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.135%2B-green)](https://fastapi.tiangolo.com)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

Your personal AI-powered study assistant – chat with an AI tutor, upload study materials, track progress, and stay focused with a built-in timer.

![Demo Screenshot](https://via.placeholder.com/800x400?text=Screenshot+coming+soon) <!-- Replace with actual screenshot later -->

## ✨ Features

- **🤖 AI Chat Assistant** – Ask questions, get explanations, and receive study tips powered by OpenAI's GPT.
- **📁 File Upload & Summarization** – Upload PDF or text files; AI generates concise summaries to help you learn faster.
- **⏱️ Study Timer** – 25-minute focus sessions with break reminders (Pomodoro-style).
- **📊 Progress Tracking** – Tracks completed sessions, levels up from Beginner to Expert, and unlocks achievements.
- **🔐 User Authentication** – Secure signup/login with JWT tokens; your data stays private.
- **🧠 Smart Study Tools** – Pre-built templates for flashcards, concept explanations, quiz generation, and more.
- **💾 Save Conversations** – Export your chat history as study notes (TXT file).
- **📱 Responsive Design** – Works seamlessly on desktop, tablet, and mobile.

## 🛠️ Tech Stack

| Component       | Technology |
|----------------|------------|
| **Backend**    | FastAPI, SQLite, SQLAlchemy, JWT, python-dotenv |
| **AI**         | OpenAI API (GPT-4o-mini) |
| **Frontend**   | HTML5, CSS3, Vanilla JavaScript |
| **File Processing** | pdfplumber, python-magic |
| **Authentication** | Passlib (bcrypt), python-jose |

## 🚀 Getting Started

### Prerequisites
- Python 3.8 or higher
- [OpenAI API key](https://platform.openai.com/api-keys)
- Git (optional, for cloning)

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/koru-ai-study-companion.git
   cd ai-study-companion