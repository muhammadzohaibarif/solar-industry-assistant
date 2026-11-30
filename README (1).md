<div align="center">

# ☀️ Solar Industry Assistant

### An AI-powered assistant for smarter solar decisions

Ask questions, size a system, and get grounded recommendations, all in one conversational interface.

![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-Backend-000000?style=for-the-badge&logo=flask&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-Frontend-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-Database-003B57?style=for-the-badge&logo=sqlite&logoColor=white)
![Llama](https://img.shields.io/badge/Llama_3.2-Ollama-7C3AED?style=for-the-badge)
![RAG](https://img.shields.io/badge/RAG-Enabled-F59E0B?style=for-the-badge)

[**🌐 Live Demo**](https://solar-industry-assistant.vercel.app/) · [**📦 Repository**](https://github.com/muhammadzohaibarif/solar-industry-assistant) · [**🚀 Quick Start**](#-quick-start)

</div>

---

## 📖 Table of Contents

- [Overview](#-overview)
- [Key Features](#-key-features)
- [Architecture](#-architecture)
- [Tech Stack](#-tech-stack)
- [Project Structure](#-project-structure)
- [Quick Start](#-quick-start)
- [Project Objectives](#-project-objectives)
- [Roadmap](#-roadmap)
- [Author](#-author)

---

## 🔆 Overview

The **Solar Industry Assistant** combines a **Large Language Model (LLM)**, **Retrieval-Augmented Generation (RAG)**, and dedicated **calculation tools** to help people understand and plan solar energy systems through natural conversation.

It can answer questions about:

| Topic | Examples |
|---|---|
| ☀️ **Panels & PV systems** | Types, output, suitability |
| 🔋 **Batteries & inverters** | Capacity, compatibility, selection |
| 📐 **System sizing** | Panel count, configuration, system type |
| ⚡ **Energy consumption** | Appliance loads, daily usage |
| 🛠️ **Installation & maintenance** | Setup guidance, upkeep |
| 💰 **Warranty & pricing** | Coverage and cost-related information |

Every answer is grounded in a structured solar knowledge base and backed by reliable calculation functions, so responses are contextual rather than generic.

---

## ✨ Key Features

### 🤖 AI-Powered Solar Chatbot
- Natural, conversational Q&A about solar energy.
- Runs **Llama 3.2 locally through Ollama**, with **Groq API** as an optional alternative.
- Context-aware replies that draw on earlier messages in the conversation.

### 📚 Retrieval-Augmented Generation (RAG)
- Pulls relevant facts from a structured knowledge base before the model responds.
- Knowledge is organized by topic: **panels, batteries, inverters, installation, maintenance, and warranties**.

### 🧮 Solar Calculation Tools

| Tool | What it does |
|---|---|
| **Solar Size Calculator** | Estimates required solar capacity and number of panels |
| **Battery Size Calculator** | Calculates the battery capacity you need |
| **Backup Time Calculator** | Estimates how long a battery will power your loads |
| **Inverter Size Calculator** | Suggests a suitable inverter capacity |
| **System Type Recommendation** | Recommends **ON-GRID**, **OFF-GRID**, or **HYBRID** |
| **Appliance Consumption Calculator** | Computes electricity usage from your appliances |

### 💬 Conversation Management
- Start new conversations at any time.
- Save, revisit, and delete past conversations.
- Keep context across a session.

### 🖥️ Interactive Interface
- Clean **Streamlit** chat UI with conversation navigation.
- **Flask** REST API powering the backend.

---

## 🧠 Architecture

The application follows a modular, layered design:

```mermaid
flowchart TD
    U([👤 User]) --> S[Streamlit Interface<br/><code>app.py</code>]
    S --> F[Flask API<br/><code>backend.py</code>]
    F --> C[Chatbot Controller<br/><code>chatbot.py</code>]
    C --> K[(Knowledge Base<br/>Retrieval)]
    C --> T[Solar Tools &<br/>Calculators]
    K --> CTX[Relevant Context]
    CTX --> L{{LLM Provider<br/>Ollama / Groq}}
    T --> L
    L --> R[Generated Response]
    R --> DB[(SQLite<br/>Conversation History)]
```

---

## 🛠️ Tech Stack

| Layer | Technology | Purpose |
|---|---|---|
| **Language** | Python | Core development |
| **LLM** | Llama 3.2 | Language model |
| **LLM Runtime** | Ollama | Local model execution |
| **LLM Alternative** | Groq API | Hosted provider option |
| **AI Technique** | RAG | Knowledge-grounded responses |
| **Backend** | Flask | REST API |
| **Frontend** | Streamlit | Chat interface |
| **Database** | SQLite | Persistent conversation storage |
| **Utilities** | Requests, Python-dotenv | API calls, environment config |
| **Deployment** | Gunicorn | Production application server |

---

## 📂 Project Structure

```text
solar-industry-assistant/
│
├── 📁 documentation/          # Project documentation
├── 📁 frontend/               # Frontend assets
├── 📁 knowledge_base/         # Solar knowledge sources
│
├── 🐍 app.py                  # Streamlit user interface
├── 🐍 backend.py              # Flask REST API
├── 🐍 chatbot.py              # Chatbot controller
├── 🐍 config.py               # Configuration settings
├── 🐍 database.py             # SQLite conversation storage
├── 🐍 knowledge_retriever.py  # RAG retrieval logic
├── 🐍 populate_knowledge.py   # Knowledge base loader
├── 🐍 recommendation.py       # System type recommendations
├── 🐍 solar_calculator.py     # Core solar calculations
├── 🐍 solar_tools.py          # Tool integration for the chatbot
├── 🐍 update_report.py        # Report updates
│
├── 📄 requirements.txt
├── 📄 Procfile
├── 📄 render.yaml
└── 📄 .gitignore
```

---

## 🚀 Quick Start

### Prerequisites
- Python 3.x
- [Ollama](https://ollama.com/) (for local LLM) **or** a [Groq](https://groq.com/) API key

### 1️⃣ Clone the repository

```bash
git clone https://github.com/muhammadzohaibarif/solar-industry-assistant.git
cd solar-industry-assistant
```

### 2️⃣ Create a virtual environment

```bash
python -m venv venv
```

Activate it:

```bash
# Windows
venv\Scripts\activate

# macOS / Linux
source venv/bin/activate
```

### 3️⃣ Install dependencies

```bash
pip install -r requirements.txt
```

### 4️⃣ Configure the LLM

<details open>
<summary><b>Option A: Ollama (local model)</b></summary>

<br>

Install Ollama, then download the model:

```bash
ollama pull llama3.2:latest
```

Set the provider (Windows Command Prompt):

```bash
set LLM_PROVIDER=ollama
```

</details>

<details>
<summary><b>Option B: Groq API (hosted model)</b></summary>

<br>

Add these to your `.env` file:

```env
LLM_PROVIDER=groq
GROQ_API_KEY=your_groq_api_key
GROQ_MODEL=openai/gpt-oss-20b
```

> [!WARNING]
> Keep your API keys private. Never commit your `.env` file.

</details>

### 5️⃣ Start the Flask backend

```bash
python backend.py
```

### 6️⃣ Launch the Streamlit app

In a **second terminal**, from the project directory:

```bash
streamlit run app.py
```

Streamlit will print a local URL in your terminal. Open it in your browser.

> [!NOTE]
> The Streamlit interface talks to the Flask backend. Make sure the backend is running and that `BACKEND_URL` points to the correct address.

---

## 🌐 Live Project

| | Link |
|---|---|
| 🚀 **Live Application** | [solar-industry-assistant.vercel.app](https://solar-industry-assistant.vercel.app/) |
| 📦 **GitHub Repository** | [muhammadzohaibarif/solar-industry-assistant](https://github.com/muhammadzohaibarif/solar-industry-assistant) |

---

## 🎯 Project Objectives

- ✅ Apply Generative AI to a practical, industry-specific problem.
- ✅ Build a domain-focused conversational assistant.
- ✅ Integrate an LLM with a structured knowledge base.
- ✅ Implement calculation tools for real solar energy requirements.
- ✅ Deliver a modular backend with an interactive frontend.
- ✅ Persist conversation history.

---

## 🗺️ Roadmap

- [ ] Expand the solar knowledge base
- [ ] Improve retrieval relevance and response accuracy
- [ ] Extend calculation and recommendation capabilities
- [ ] Refine user experience and interface design
- [ ] Add validation and testing for calculation results

---

## 👨‍💻 Author

**Muhammad Zohaib Arif**

| | |
|---|---|
| **Project** | Solar Industry Assistant |
| **Domain** | Artificial Intelligence / Generative AI |
| **Core Technologies** | Python, Llama 3.2, Ollama, RAG, Flask, Streamlit, SQLite |

<div align="center">

*Combining conversational intelligence, domain knowledge, and practical solar calculation tools.*

⭐ If you find this project useful, consider giving it a star!

</div>
