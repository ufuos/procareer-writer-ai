# 🧠 ProCareer Writer AI

**ProCareer Writer AI** is a production-ready **AI Resume & Cover Letter Writer** built with **Django**, **LangChain**, **n8n**, and a modern **Lovable AI React UI**.  
It automates resume and cover letter generation using LLMs, structured prompts, memory, and workflow orchestration — all fully containerized with Docker.

---

## 🚀 Features

- ✨ AI-powered **Resume & Cover Letter Generation**
- 🧩 Modular **LangChain AI Agent** (prompts, tools, memory, schemas)
- 🔁 **n8n workflows** for automation and orchestration
- 🧠 Context-aware generation using memory
- 🔐 Secure environment configuration with `.env`
- ⚡ Modern **Lovable AI (React + Vite + TypeScript)** frontend
- 🐳 Fully **Dockerized** (Backend, Frontend, n8n)
- ☁️ Deployment-ready for **Render / Railway / VPS**

---

## 🏗️ Tech Stack

### Backend
- **Django + Django REST Framework**
- **LangChain**
- **OpenAI / LLM APIs**
- PostgreSQL / SQLite (configurable)
- Docker

### Frontend
- **Lovable AI UI**
- React + TypeScript
- Vite
- Axios

### Automation
- **n8n**
- Webhooks & Workflow Automation

---

## 📁 Project Structure

```text
procareer-writer-ai/
├── backend/                 # Django + LangChain backend
│   ├── config/              # Django project settings
│   ├── ai_agent/            # AI agent logic (LLM, chains, tools, memory)
│   ├── writer/              # Resume & cover letter domain logic
│   ├── users/               # User management
│   ├── common/              # Shared utilities & helpers
│   ├── static/              # Django admin static files
│   ├── Dockerfile
│   ├── requirements.txt
│   ├── manage.py
│   ├── entrypoint.sh
│   ├── .env
│   └── .env.example
│
├── n8n/                     # Workflow automation
│   ├── Dockerfile
│   ├── .env
│   └── workflows/
│       └── resume-writer.json
│
├── frontend/
│   └── lovable-ui/          # React + Lovable AI UI
│       ├── Dockerfile
│       ├── public/
│       └── src/
│           ├── api/
│           ├── components/
│           ├── pages/
│           ├── App.tsx
│           └── main.tsx
│
├── docker-compose.yml       # Multi-service orchestration
├── .gitignore
└── README.md
