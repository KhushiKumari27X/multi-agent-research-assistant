# Multi-Agent Research Assistant

An **Agentic AI** application built with **LangGraph** that autonomously plans research tasks, performs web search, coordinates multiple AI agents, and generates structured research reports with citations and relevant images.

The project demonstrates **AI agent orchestration, parallel execution, retrieval-augmented research, prompt engineering, and automated report generation** using modern LLM frameworks.

---

# Features

- Multi-Agent workflow using LangGraph
- AI Orchestrator for workflow coordination
- Planner Agent for research planning
- Router Agent for dynamic task routing
- Parallel Worker Agents for concurrent execution
- Reducer Agent for result aggregation
- Web Search using Tavily Search API
- LLM-powered report generation using Groq (Llama 3.3)
- Automatic citation generation
- Automatic image retrieval and placement
- Markdown research report generation
- Interactive Streamlit-based user interface

---

# Architecture

```text
               User Query
                    │
                    ▼
            Planner Agent
                    │
                    ▼
             Router Agent
                    │
        ┌───────────┴───────────┐
        ▼                       ▼
   Worker Agent 1         Worker Agent 2
        │                       │
        └───────────┬───────────┘
                    ▼
             Reducer Agent
                    │
                    ▼
          Report Generation
                    │
                    ▼
              Streamlit UI
```

---

# Tech Stack

## AI Frameworks

- LangGraph
- LangChain

## Large Language Model

- Groq (Llama 3.3)

## Search

- Tavily Search API

## Backend

- Python

## Frontend

- Streamlit

## Utilities

- python-dotenv

---

# Project Structure

```text
multi-agent-research-assistant/

├── app/
│   ├── bwa_backend.py
│   └── bwa_frontend.py
│
├── notebooks/
│   ├── Development notebooks
│
├── sample_reports/
│   ├── Generated research reports
│
├── images/
│   ├── Generated images
│
├── requirements.txt
├── README.md
└── .gitignore
```

---

# Installation

Clone the repository

```bash
git clone https://github.com/KhushiKumari27X/multi-agent-research-assistant.git

cd multi-agent-research-assistant
```

Create a virtual environment

```bash
python -m venv .venv
```

Activate the environment

### Windows

```bash
.venv\Scripts\activate
```

### Linux / macOS

```bash
source .venv/bin/activate
```

Install dependencies

```bash
pip install -r requirements.txt
```

---

# Environment Variables

Create a `.env` file in the project root.

```text
GROQ_API_KEY=your_groq_api_key
TAVILY_API_KEY=your_tavily_api_key
OPENAI_API_KEY=your_openai_api_key
```

---

# Run the Application

```bash
streamlit run app/bwa_frontend.py
```

---

# Concepts Demonstrated

- Agentic AI
- Multi-Agent Systems
- AI Workflow Orchestration
- Parallel AI Agent Execution
- Prompt Engineering
- LLM Integration
- Retrieval-Augmented Research
- API Integration
- Report Generation Pipeline

---

# Future Enhancements

- PDF and DOCX export
- User authentication
- Report history
- Agent memory
- Multiple report templates
- Vector database integration
- Additional research tools
- Docker deployment

---

# Screenshots

### Home Page

> Add a screenshot after deployment.

```
images/home.png
```

### Generated Report

> Add a screenshot after generating a report.

```
images/report.png
```

---

# License

This project is licensed under the MIT License.

---

# Author

**Khushi Kumari**

B.Tech Computer Science Student

GitHub: https://github.com/KhushiKumari27X

LinkedIn: *Add your LinkedIn profile link here.*
