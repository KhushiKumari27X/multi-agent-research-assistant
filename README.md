# Multi-Agent Research Assistant

An Agentic AI application built using LangGraph that autonomously plans research tasks, performs web research, coordinates multiple AI agents, and generates structured research reports with citations and relevant images.

## Features

- Multi-Agent Workflow using LangGraph
- Planner Agent for task decomposition
- Router Agent for deciding when web research is needed
- Multiple Worker Agents for parallel execution
- Reducer Agent to merge outputs
- Web Search using Tavily API
- Automatic image generation and placement
- Streamlit-based interactive UI
- Markdown report generation

## Tech Stack

- Python
- LangGraph
- LangChain
- Streamlit
- Tavily API
- Groq / OpenAI
- dotenv

## Project Structure

```text
app/
├── bwa_backend.py
└── bwa_frontend.py

notebooks/
├── Development notebooks

sample_reports/
├── Example generated reports

images/
├── Generated images

requirements.txt
README.md
```

## Installation

```bash
git clone https://github.com/<your-username>/multi-agent-research-assistant.git
cd multi-agent-research-assistant

python -m venv .venv

# Windows
.venv\Scripts\activate

pip install -r requirements.txt
```

Create a `.env` file with:

```text
GROQ_API_KEY=your_key
TAVILY_API_KEY=your_key
OPENAI_API_KEY=your_key
```

Run the application:

```bash
streamlit run app/bwa_frontend.py
```

## Future Improvements

- PDF export
- Authentication
- Report history
- Multiple report templates
- More external research tools

## Author

Khushi Kumari