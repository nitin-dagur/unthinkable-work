
Project purpose

Build a small, production-oriented AI Customer Support Bot which:

Answers FAQ-style questions using an LLM.

Maintains short session context for follow-ups.

Escalates to a "human" simulation when confidence is low.

Exposes a REST API and simple React chat UI.

Tech stack (recommended)

Backend: Node.js + Express

LLM: OpenAI-compatible SDK or any LLM HTTP API

Database: PostgreSQL (or SQLite for local dev) for session storage

Frontend: React + Vite + Tailwind CSS

Auth: optional JWT for session persistence

Containerization: Docker + docker-compose
