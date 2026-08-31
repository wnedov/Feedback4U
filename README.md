# Feedback4U

A team-built prototype for AI-assisted, rubric-aligned feedback between students and teachers.

Feedback4U combines a React frontend, FastAPI backend, PostgreSQL application data, pgvector-backed retrieval, and structured LLM-generated feedback.

> This was a collaborative team project. This repository preserves work from multiple contributors and merges from the `start-up-china-2025/feedback4-u` Gitee project; my individual contributions are outlined below.

## My Contributions

My work focused on application integration and reliability:

- Containerised and integrated the frontend, backend, RAG service, and two PostgreSQL services with Docker Compose.
- Made database and service connectivity environment-aware and added the backend dependencies required for PostgreSQL, pgvector, and RAG.
- Added an explicit Gemini response schema so rubric feedback is returned as machine-readable JSON.
- Improved frontend handling of alternate or malformed feedback structures, criteria rendering, grade calculation, and missing or non-numeric grade values.

## Running Prototype

<p align="center"><img src="assets/running-prototype.jpg" alt="Feedback4U web application running locally through Docker Compose" width="100%"></p>

The containerised development stack serves the React application together with the application API, retrieval service, and databases.

## System Overview

<p align="center"><img src="assets/system-architecture.svg" alt="React frontend connected to FastAPI, PostgreSQL application data, a RAG service, and PostgreSQL pgvector retrieval, orchestrated with Docker Compose" width="100%"></p>

Students submit work through the React application. FastAPI handles authentication, courses, assignments, enrolments, and submissions, then calls the RAG service for feedback. Reference documents are embedded in pgvector and retrieved as context for structured, rubric-aligned LLM output.

## Key Features

- JWT authentication with separate admin, teacher, and student roles.
- Course, enrolment, assignment, and submission workflows.
- Reference-document ingestion and pgvector similarity search.
- RAG-assisted feedback returned through a defined JSON schema.
- Student and teacher views for feedback, grades, and course statistics.
- One-command local orchestration through Docker Compose.

## Tech Stack

| Layer | Technologies |
|---|---|
| Frontend | React, React Router, Material UI, Bootstrap |
| API | FastAPI, SQLAlchemy, Pydantic, JWT |
| Data | PostgreSQL, pgvector |
| AI | Retrieval-augmented generation, Gemini-compatible structured output, configurable embedding providers |
| Infrastructure | Docker, Docker Compose |

## Quick Start

The default Compose configuration uses Gemini for feedback generation and Gitee for embeddings, so both API keys are required.

```bash
git clone https://github.com/wnedov/Feedback4U.git
cd Feedback4U

cp backend/RAG/.env.example backend/RAG/.env
# Add GEMINI_API_KEY and GITEE_API_KEY to backend/RAG/.env

docker compose up --build
```

Once the stack is running:

- Frontend: `http://localhost:3000`
- FastAPI documentation: `http://localhost:8000/docs`
- RAG API documentation: `http://localhost:8082/docs`
- Adminer: `http://localhost:8080`

Database credentials, ports, and RAG provider choices can be overridden through the environment variables in [`docker-compose.yml`](docker-compose.yml).

## Repository Structure

```text
Feedback4U/
├── feedback/              React frontend
├── backend/               FastAPI application and database models
│   └── RAG/               retrieval, embeddings, and LLM feedback service
├── ragdb/                 standalone RAG database configuration
├── assets/                README architecture and project diagrams
├── docker-compose.yml     integrated local stack
└── start.sh               convenience startup script
```
