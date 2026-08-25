# 🩺 Agentic AI Healthcare Appointment Assistant

<div align="center">

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=flat&logo=python&logoColor=white)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-005571?style=flat&logo=fastapi)](https://fastapi.tiangolo.com/)
[![LangGraph](https://img.shields.io/badge/🦜🔗_LangGraph-Agentic-green)](https://github.com/langchain-ai/langgraph)
[![LangChain](https://img.shields.io/badge/🦜🔗_LangChain-Providers-blue)](https://python.langchain.com/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=flat&logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)](https://www.docker.com/)
[![React](https://img.shields.io/badge/React-TypeScript-61DAFB?style=flat&logo=react&logoColor=black)](https://react.dev/)

**An intelligent, agentic healthcare scheduling assistant powered by LangGraph, FastAPI MCP tools, and natural language understanding.**

[🐛 Report Issue](https://github.com/amangupta20044/Agentic-appointment-booking/issues) · [✨ Request Feature](https://github.com/amangupta20044/Agentic-appointment-booking/issues)

</div>

---

## 📖 Table of Contents

- [Overview](#-overview)
- [Key Features](#-key-features)
- [Tech Stack](#-tech-stack)
- [Architecture](#-architecture)
- [Project Structure](#-project-structure)
- [How It Works](#-how-it-works)
- [Prerequisites](#-prerequisites)
- [Installation & Setup](#-installation--setup)
- [Environment Variables](#-environment-variables)
- [Running Locally](#-running-locally)
- [Testing](#-testing)
- [License](#-license)
- [Acknowledgements](#-acknowledgements)
- [Author & Maintainer](#-author--maintainer)

---

## 🌟 Overview

The **Agentic AI Appointment Assistant** is a full-stack, AI-powered healthcare scheduling application. It enables patients and users to find doctors, check schedule availability, book appointments, and review existing bookings using natural language interaction instead of traditional multi-step web forms.

The system uses **LangGraph** for multi-step reasoning and tool decision-making, connected to a **FastAPI MCP (Model Context Protocol)** server backed by **PostgreSQL** (or SQLite) for persistent data storage, and served via a modern **React + TypeScript** user interface.

> **Example Query:** *"Book an appointment with Dr. Sharma tomorrow at 3 PM"* → The agent analyzes the user's intent, queries doctor availability via MCP tools, creates the database appointment record, and generates a conversational confirmation.

---

## 🚀 Key Features

The conversational agent operates dynamically by invoking specific system tools based on user input:

- 🩺 **List Doctors (`list_doctors`)**: Retrieves all available doctors and their medical specializations.
- 📅 **Check Availability (`doctor_availability`)**: Validates doctor availability for a requested date and time slot.
- 📝 **Book Appointment (`book_appointment`)**: Registers a new appointment slot for a patient.
- 📋 **View Appointments (`check_all_appointments`)**: Lists scheduled patient appointments.
- ✉️ **Email Notifications (`send_email_gmail`)**: Sends appointment confirmation details via Gmail SMTP (optional).

| Feature | Description |
|---|---|
| 🤖 **Intelligent Reasoning** | LangGraph agent handles multi-step decision-making and slot validation |
| 🗣️ **Conversational Interface** | Natural language appointment booking without manual web forms |
| ⚡ **MCP Tool Server** | FastAPI-powered Model Context Protocol server exposing scheduling tools |
| 🗄️ **Persistent Data Storage** | PostgreSQL / SQLAlchemy backend for persistent doctor and appointment records |
| 🐳 **Docker Ready** | Containerized database setup via Docker Compose |
| 🖥️ **Modern UI** | React + TypeScript + Vite frontend styled with Tailwind CSS and Shadcn UI |

---

## 🛠️ Tech Stack

### Backend
- **Agent Orchestration**: [LangGraph](https://github.com/langchain-ai/langgraph)
- **LLM Framework**: [LangChain](https://github.com/langchain-ai/langchain) & [Groq API](https://groq.com/)
- **API & MCP Server**: [FastAPI](https://fastapi.tiangolo.com/) & [FastAPI-MCP](https://github.com/jlowin/fastapi-mcp)
- **Database & ORM**: [PostgreSQL](https://www.postgresql.org/) / [SQLite](https://www.sqlite.org/) with [SQLAlchemy](https://www.sqlalchemy.org/)
- **Validation**: [Pydantic v2](https://docs.pydantic.dev/)
- **Containerization**: [Docker](https://www.docker.com/) & Docker Compose
- **Python Package Manager**: [uv](https://github.com/astral-sh/uv)

### Frontend
- **Framework**: [React 18](https://react.dev/) + [TypeScript](https://www.typescriptlang.org/)
- **Build Tool**: [Vite](https://vitejs.dev/)
- **Styling & Components**: [Tailwind CSS](https://tailwindcss.com/) + [Shadcn UI](https://ui.shadcn.com/)
- **Testing**: [Vitest](https://vitest.dev/)

---

## 🏛️ Architecture

```text
User (Natural Language)
        │
        ▼
  ┌─────────────┐
  │  React UI   │  ← Chat interface (TypeScript + Vite) [Port 5173]
  └──────┬──────┘
         │ HTTP POST /chat
         ▼
  ┌─────────────────────┐
  │   FastAPI Chat      │  ← Session memory & LangGraph agent runtime [Port 8001]
  └──────────┬──────────┘
             │
             ▼
  ┌─────────────────────┐
  │   LangGraph Agent   │  ← Intent recognition, tool selection, reasoning
  └──────────┬──────────┘
             │ Tool execution via MCP (SSE)
             ▼
  ┌─────────────────────┐
  │   MCP Tool Server   │  ← FastAPI endpoints for appointment logic [Port 8000]
  └──────────┬──────────┘
             │ SQLAlchemy ORM
             ▼
  ┌─────────────────────┐
  │  PostgreSQL / DB    │  ← Doctors & appointments persistent storage
  └─────────────────────┘
```

---

## 📂 Project Structure

```text
Agentic-appointment-booking/
│
├── backend/
│   ├── agents/
│   │   ├── agent.py          # LangGraph agent graph definition & prompt
│   │   ├── mcp_client.py     # MCP client for tool fetching
│   │   └── providers.py      # LLM provider configuration
│   │
│   ├── chat/
│   │   ├── chat.py           # Chat API endpoint (/chat) on Port 8001
│   │   └── prototype.ipynb   # Prototyping notebook
│   │
│   ├── mcp/
│   │   ├── db/
│   │   │   ├── database.py   # SQLAlchemy models & DB connection
│   │   │   ├── doctors.jsonl # Initial doctor seed data
│   │   │   ├── initial_setup.py  # DB initialization & seeding script
│   │   │   └── schemas.py    # Pydantic request/response schemas
│   │   ├── client.py         # MCP client helper script
│   │   └── server.py         # FastAPI MCP tool server on Port 8000
│   │
│   ├── tests/
│   │   └── run_cli.py        # Interactive CLI runner for testing
│   │
│   ├── docker-compose.yml    # Docker Compose setup for PostgreSQL
│   ├── Dockerfile            # Backend Dockerfile
│   └── pyproject.toml        # Python dependencies (uv)
│
├── frontend/                 # React + TypeScript Vite frontend
│   ├── src/
│   │   └── components/
│   │       └── ChatInterface.tsx  # Main chat component
│   └── package.json
│
├── tests/                    # Integration tests
│   ├── agent_test.py
│   └── db_test.py
│
└── README.md
```

---

## 🔑 Environment Variables

Create a `.env` file in the `backend/` directory with the following configuration placeholders:

```env
# Database Connection (PostgreSQL or SQLite)
DB_URL=postgresql+psycopg2://myuser:mypassword@localhost:5432/school
DATABASE_URL=postgresql+psycopg2://myuser:mypassword@localhost:5432/school

# MCP Server Endpoint
MCP_SERVER_URL=http://localhost:8000/mcp/

# LLM Provider API Key (Required)
GROQ_API_KEY=your_groq_api_key

# Gmail Confirmation Notifications (Optional)
EMAIL_ADDRESS=your_email@gmail.com
APP_PASSWORD=your_gmail_app_password
```

---

## ⚡ Getting Started & Running Locally

### Prerequisites

- **Python 3.10+** (or [uv](https://github.com/astral-sh/uv))
- **Node.js 18+** & **npm**
- **Docker** (optional, for PostgreSQL container)

### 1. Clone the Repository

```bash
git clone https://github.com/amangupta20044/Agentic-appointment-booking.git
cd Agentic-appointment-booking
```

### 2. Set Up the Backend Environment

```bash
cd backend

# Create virtual environment and install dependencies using uv
uv sync
```

### 3. Initialize the Database

Start PostgreSQL via Docker (or use SQLite fallback):

```bash
# Option A: Start PostgreSQL container
docker compose up -d postgres

# Option B: Run database setup script to create tables and seed doctors
PYTHONPATH=. uv run python mcp/db/initial_setup.py
```

### 4. Start Backend Services

**Terminal 1 — Start MCP Tool Server (Port 8000)**:
```bash
cd backend
PYTHONPATH=. uv run python mcp/server.py
```

**Terminal 2 — Start Chat API Service (Port 8001)**:
```bash
cd backend
PYTHONPATH=. uv run python chat/chat.py
```

### 5. Start the Frontend UI

**Terminal 3 — Start React Frontend**:
```bash
cd frontend
npm install
npm run dev
```

Open [http://localhost:5173](http://localhost:5173) in your browser to start interacting with the Healthcare Assistant.

---

## 🧪 Testing

```bash
# Run database integration tests
cd backend
PYTHONPATH=. uv run pytest ../tests/db_test.py

# Run CLI agent test harness
cd backend
PYTHONPATH=. uv run python tests/run_cli.py
```

---

## 📄 License

This project is open-source under the [MIT License](LICENSE).

---

## 🙏 Acknowledgements & Credits

- Originally created by [Mshahnawaz1](https://github.com/Mshahnawaz1/Agentic-appointment-booking).
- Built with [LangGraph](https://github.com/langchain-ai/langgraph), [FastAPI](https://fastapi.tiangolo.com/), and [FastAPI-MCP](https://github.com/jlowin/fastapi-mcp).

---

## 👤 Author & Maintainer

**Aman Gupta**
- **GitHub**: [amangupta20044](https://github.com/amangupta20044)
- **LinkedIn**: [Add your LinkedIn URL]
- **Email**: [Add your email]
