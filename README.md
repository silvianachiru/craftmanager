# CraftManager

A full-stack web application for organizing and managing creative workshops: events, participants, registrations and feedback. Built as my bachelor's thesis project at "Ovidius" University of Constanța (Computer Science, 2026).


## Features

- **Workshop management** – create, edit and browse workshops; active and past workshops shown separately
- **Registrations** – participants sign up for workshops, with registration status tracking
- **Reviews & feedback** – participants leave reviews after attending (duplicate submissions prevented)
- **Authentication** – secure login with JWT and role-based access
- **AI module** – a locally running Llama 3 model (via Ollama) that summarizes participant feedback

## Tech Stack

| Layer | Technologies |
|---|---|
| Frontend | React, Bootstrap, REST API consumption |
| Backend | Python, FastAPI, JWT authentication, data validation |
| Database | PostgreSQL |
| AI | Llama 3 via Ollama (runs locally) |

## Project Structure

```
craftmanager/
├── backend/              # FastAPI REST API
├── frontend/             # React single-page app
└── craftmanager_db.sql   # Database schema and sample data
```

## Getting Started

### Prerequisites
- Python 3.10+
- Node.js 18+
- PostgreSQL
- [Ollama](https://ollama.com) with the `llama3` model (for the AI module)

### 1. Database
```bash
createdb craftmanager
psql -d craftmanager -f craftmanager_db.sql
```

### 2. Backend
```bash
cd backend
pip install -r requirements.txt
uvicorn main:app --reload
```
API runs at `http://localhost:8000` (interactive docs at `/docs`).

### 3. Frontend
```bash
cd frontend
npm install
npm start
```

### 4. AI module (optional)
```bash
ollama pull llama3
```


## What I Learned

- Designing a REST API and connecting it to a React frontend end to end
- Modeling relational data in PostgreSQL (workshops, users, registrations, reviews)
- Implementing JWT authentication and handling edge cases in registration logic
- Integrating and evaluating a local LLM inside a real application

