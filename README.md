# Multi-Agent Research Assistant

An **Agentic AI** application built using **LangGraph** that autonomously plans research tasks, performs web search, coordinates multiple AI agents, and generates structured research reports with citations and relevant images.

The project demonstrates **AI agent orchestration, workflow routing, parallel execution, retrieval-augmented research (RAG-style search), prompt engineering, and automated report generation** using modern LLM frameworks.

## 🔗 Links

-  **Live Demo:** [Launch App](https://multi-agent-research-assistant-npezian4c7sdecupepan44.streamlit.app)
-  **GitHub:** [Repository](https://github.com/KhushiKumari27X/multi-agent-research-assistant)
---

## Demo

### Chat Interface

![Report](assets/main.png)

---

### Employee Context + Personalized Response

![](assets/sec.png)

---


# Features

- Multi-Agent workflow powered by LangGraph
- Planner Agent for research task decomposition
- Router Agent for deciding whether external web research is required
- Research Agent using Tavily Search API
- Parallel Worker Agents for generating report sections
- Reducer Agent for aggregating outputs into a coherent report
- LLM-powered report generation using Groq (Llama 3.3)
- Automatic citation generation
- Automatic image retrieval and placement
- Markdown report generation
- Interactive Streamlit-based user interface

---

# Architecture
![Architecture](assets/arch_dig.png)

```text
                     User
                       │
                       ▼
              Research Topic Input
                       │
                       ▼
               Planner Agent
      (Breaks topic into subtasks)
                       │
                       ▼
               Router Agent
 (Determines if web research is required)
                       │
           ┌───────────┴───────────┐
           ▼                       ▼
   Research Agent          Worker Agents
 (Tavily Web Search)   (Generate report sections)
           └───────────┬───────────┘
                       ▼
               Reducer Agent
     (Combines all generated sections)
                       │
                       ▼
          Report Generation Agent
    (Adds citations & relevant images)
                       │
                       ▼
                 Streamlit UI
```

---

# Tech Stack

### AI Frameworks

- LangGraph
- LangChain

### Large Language Model

- Groq (Llama 3.3)

### Search

- Tavily Search API

### Backend

- Python

### Frontend

- Streamlit

### Utilities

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
│   ├── Example generated reports
│
├── images/
│   ├── Generated images
│
├── requirements.txt
├── README.md
└── .gitignore

---

# Workflow

1. User enters a research topic.
2. Planner Agent breaks the topic into smaller research tasks.
3. Router Agent determines whether web search is required.
4. Research Agent retrieves relevant information using Tavily Search.
5. Multiple Worker Agents generate different sections of the report in parallel.
6. Reducer Agent merges all outputs into a structured report.
7. The Report Generation Agent formats the final report with citations and relevant images.
8. The completed report is displayed in the Streamlit interface.

---

# Concepts Demonstrated

- Agentic AI
- Multi-Agent Systems
- AI Workflow Orchestration
- LangGraph State Graph
- Parallel Agent Execution
- Prompt Engineering
- LLM Integration
- Retrieval-Augmented Research
- API Integration
- Automated Report Generation

---

# Sample Output

The generated report includes:

- Executive Summary
- Introduction
- Research Findings
- Recent Developments
- Supporting Evidence
- Citations
- Relevant Images
- Conclusion

---

# Future Enhancements

- PDF & DOCX export
- User authentication
- Report history
- Agent memory
- Vector database integration
- Additional search providers
- Docker support
- Cloud deployment

---

# Screenshots

## Home Page

> Add a screenshot after deployment.

```
images/home.png
```

## Generated Report

> Add a screenshot after generating a report.

```
images/report.png
```

---


---

# Author

**Khushi Kumari**
GitHub: https://github.com/KhushiKumari27X
