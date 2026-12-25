# StoryShield

StoryShield is a reading assistant app that lets a user upload a book, read it in-app, and ask spoiler-safe questions about the current reading context.

## Features

- User authentication
- PDF upload
- Book reader view
- Reading progress tracking
- PDF text extraction and chapter grouping
- Chroma vector indexing for retrieval
- LLM-based reading assistant with spoiler-safe guardrails

## Tech stack

- Backend: Flask
- Frontend: React + Vite
- Database: MongoDB
- Vector store: Chroma
- PDF parsing: PyMuPDF
- LLM: Groq

## Project structure

```text
storyshield/
├── backend/
│   ├── app/
│   ├── uploads/
│   ├── chroma_data/
│   ├── venv/
│   ├── .env
│   ├── .gitignore
│   ├── requirements.txt
│   └── run.py
├── frontend/
│   ├── src/
│   ├── node_modules/
│   ├── package.json
│   └── vite.config.js
├── .env.example
├── .gitignore
├── README.md
└── .venv/
```

## Setup

### 1. Clone the repo

```bash
git clone <your-repo-url>
cd storyshield
```

### 2. Create environment files

Copy the sample environment file and fill in your values:

### 3. Backend setup

```Powershell
cd backend
python -m venv venv
venv/Scripts/activate
pip install -r requirements.txt
```

### 4. Frontend setup

```Powershell
cd ../frontend
npm install
```

## Running the app


The backend runs on:

```text
http://localhost:5000
```

### Frontend

```powershell
cd frontend
npm run dev
```

The frontend runs on:

```text
http://localhost:5173
```

## Notes

- `.env` and generated local data are intentionally not committed to Git.
- Uploaded PDFs and Chroma data are generated locally during app use.
- If you are using Groq, add your key to `.env` before running the chatbot.

## Deploying to Render

1. Make sure you have a MongoDB Atlas URI and Groq API key. MongoDB must allow connections from Render.
2. In Render, choose **New > Blueprint** and select this GitHub repository.
3. Apply the Blueprint. When prompted, provide `MONGO_URI` and `GROQ_API_KEY`; Render creates the backend and frontend services and wires their API URL.
4. Wait for both services to finish deploying, then open the frontend service URL.

The backend uses Render's free web-service plan and temporary local storage. Chroma indexes and uploaded PDFs can be lost when the service restarts or redeploys, and the free service may spin down while idle.

## Git hygiene

This project includes a root `.gitignore` to exclude local secrets, generated data, and dependency folders from version control.
