# AI Codebase Explainer

> Understand any codebase in minutes using AI-powered architecture analysis, dependency visualization, and intelligent repository walkthroughs.

---

## 🚀 Overview

AI Codebase Explainer is a full-stack AI-powered platform that helps developers, students, and teams quickly understand unfamiliar repositories.

Users can upload a GitHub repository or project ZIP file, and the system automatically analyzes:

- Project architecture
- File structure
- Dependencies
- Execution flow
- APIs
- Important modules
- Bugs & code smells
- Improvement suggestions

The platform also generates interactive dependency graphs and AI-powered explanations for faster onboarding and learning.

---

# ✨ Features

## 📁 Repository Upload
- Upload GitHub repositories
- Upload ZIP projects
- Parse local project structures

---

## 🧠 AI Architecture Analysis
AI explains:
- Frontend structure
- Backend structure
- Database relationships
- API flow
- Authentication flow
- State management

---

## 🔍 Intelligent Code Understanding
- Function summaries
- Module explanations
- Route analysis
- Dependency tracing
- Service relationships

---

## 🌐 Interactive Dependency Graph
Visualize:
- File imports
- Function calls
- API relationships
- Database access flow

Features:
- Zoom & pan
- Clickable nodes
- Search files/functions
- Trace dependency chains

---

## 🐞 Bug & Improvement Detection
AI identifies:
- Potential bugs
- Performance issues
- Unused dependencies
- Security vulnerabilities
- Optimization opportunities

---

## 📚 AI-Powered Documentation
Generate:
- README files
- API documentation
- Architecture documentation
- Project walkthroughs

---

## 💬 Chat With Codebase
Ask questions like:
- “How does authentication work?”
- “Where is this API used?”
- “Explain this folder.”
- “Which files depend on this service?”

---

# 🛠 Tech Stack

## Frontend
- Next.js
- Tailwind CSS
- React Flow

## Backend
- FastAPI

## AI & Parsing
- OpenAI API
- Tree-sitter
- AST Parsing
- RAG Architecture

## Database
- PostgreSQL
- Neo4j

## Vector Database
- Pinecone

## Deployment
- Vercel
- Railway

---

# 🧩 System Architecture

```txt
Frontend (Next.js)
        ↓
Backend API (FastAPI)
        ↓
Code Parsing Engine
(AST + Dependency Builder)
        ↓
Vector Embeddings + Neo4j Graph
        ↓
OpenAI API
```

---

# ⚙️ How It Works

## Step 1 — Repository Upload
User uploads:
- GitHub URL
- ZIP file
- Local project

---

## Step 2 — Code Parsing
The backend:
- scans folders
- extracts imports/exports
- analyzes functions/classes
- builds dependency relationships

---

## Step 3 — Dependency Graph Generation
The system creates:
- module relationships
- API flows
- component graphs
- service interactions

---

## Step 4 — AI Analysis
Structured repository information is sent to the AI model for:
- architecture explanation
- bug detection
- improvement suggestions
- documentation generation

---

## Step 5 — Interactive Visualization
Users explore:
- architecture maps
- execution flow
- file dependencies
- service relationships

---

# 📦 Folder Structure

```txt
ai-codebase-explainer/
│
├── frontend/
│   ├── components/
│   ├── pages/
│   ├── graph/
│   └── utils/
│
├── backend/
│   ├── api/
│   ├── parsers/
│   ├── services/
│   ├── embeddings/
│   └── graph_engine/
│
├── database/
│
├── docs/
│
└── README.md
```

---

# 📄 License

MIT License
