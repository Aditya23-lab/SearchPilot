# SearchPilot
### Multi-Agent AI Research Assistant

SearchPilot is a LangGraph-powered multi-agent research system that converts complex research queries into structured, source-backed reports.

It coordinates specialized AI agents to plan research, retrieve information from multiple sources, evaluate source quality and generate reports with traceable references.

## Key Features

- **Multi-Agent Orchestration:** Five specialized agents coordinate the research workflow using LangGraph.
- **Parallel Research:** Breaks complex queries into smaller tasks and executes research branches concurrently.
- **Multi-Source Retrieval:** Supports DuckDuckGo web search, arXiv paper discovery and PDF uploads.
- **Source Credibility Scoring:** Evaluates sources using authority, relevance, recency and trust heuristics.
- **Iterative Research:** Identifies information gaps and performs additional research within configured execution limits.
- **Traceable Citations:** Builds report references from retrieved source records.
- **Persistent History:** Stores research sessions locally for future access and follow-up questions.
- **Report Export:** Generates downloadable Markdown and PDF reports.

## Architecture

SearchPilot uses a five-agent workflow built with LangGraph.

```text
                    USER QUERY
                         |
                         v
                  PLANNER AGENT
                         |
                         v
                PARALLEL RESEARCH
                  /      |      \
                WEB    ARXIV    PDF
                  \      |      /
                         |
                         v
                   CRITIC AGENT
                         |
                         v
                  REFLECTOR AGENT
                         |
                  Research Required?
                    /          \
                  YES           NO
                   |             |
                   v             v
              RESEARCHER      WRITER
                   |             |
                   +--->         |
                                 v
                         FINAL REPORT
```

### Agent Responsibilities

| Agent | Responsibility |
|---|---|
| Planner | Decomposes the research query into focused sub-questions. |
| Researcher | Searches multiple sources and summarizes retrieved information. |
| Critic | Evaluates source credibility, relevance and research completeness. |
| Reflector | Controls refinement iterations and stopping conditions. |
| Writer | Generates the final structured report with references. |

The workflow uses LangGraph's parallel `Send` execution and bounded refinement loops.

## Technology Stack

| Component | Technology |
|---|---|
| Language | Python 3.11+ |
| Agent Framework | LangGraph |
| LLM Integration | LangChain, OpenAI-compatible APIs |
| Local Inference | Ollama |
| Web Search | DuckDuckGo (ddgs) |
| Academic Search | arXiv |
| PDF Processing | PyPDF |
| Frontend | Streamlit |
| PDF Export | FPDF2 |
| Configuration | Python dotenv |
| Package Management | uv |

## Project Structure

```text
SearchPilot/
│
├── agents/
│   ├── planner.py
│   ├── researcher.py
│   ├── critic.py
│   ├── reflector.py
│   └── writer.py
│
├── tools/
│   ├── search.py
│   ├── arxiv.py
│   ├── pdf_loader.py
│   └── credibility.py
│
├── data/
├── .streamlit/
│
├── app.py
├── graph.py
├── state.py
├── config.py
├── llm.py
├── memory.py
├── pyproject.toml
├── .env.example
├── LICENSE
└── README.md
```

## Installation & Setup

### Prerequisites

- Python 3.11+
- Git
- Ollama
- API key for a supported reasoning backend

### 1. Clone the repository

```bash
git clone https://github.com/Aditya23-lab/SearchPilot.git
cd SearchPilot
```

### 2. Install dependencies

```bash
uv sync
```

### 3. Configure environment variables

Create a `.env` file using `.env.example`.

```env
OPENAI_API_KEY=your_api_key
OPENAI_MODEL=gpt-4o-mini

OLLAMA_BASE_URL=http://localhost:11434
```

Alternatively, configure the supported Agnes AI backend.

### 4. Download a local model

```bash
ollama pull llama3.1:8b
```

### 5. Launch the application

```bash
streamlit run app.py
```

Open `http://localhost:8521` in your browser.

## Usage

1. Enter a research question.
2. Select the research depth and model configuration.
3. Optionally upload a reference PDF.
4. Start the research workflow.
5. Monitor agent execution and review retrieved sources.
6. Explore the generated report and export it as Markdown or PDF.
7. Continue previous research sessions through the application.

## Engineering Design

**Controlled agent execution**

Research iterations are limited through configurable revision and execution limits to prevent unbounded research loops.

**Deterministic source assessment**

Source credibility is calculated using explicit heuristics instead of relying entirely on LLM-generated scores.

**Reference traceability**

The final reference section is assembled programmatically from retrieved source records.

**Hybrid model execution**

Local Ollama models handle source summarization, while a configurable hosted reasoning model handles planning, critique and synthesis.

**Persistent research history**

Research sessions are stored in a local JSON file and can be revisited or extended.

## Current Limitations

- Research history uses local JSON storage without encryption.
- Research quality depends on source availability and model reliability.
- Persistent research memory does not yet use a dedicated vector database.
- Systematic evaluation benchmarks and automated failure analysis remain future development areas.

## Roadmap

- Develop a benchmark-based agent evaluation framework.
- Measure retrieval relevance and citation accuracy.
- Introduce prompt-injection testing and stronger safety controls.
- Improve agent execution tracing and error monitoring.
- Explore vector-based persistent research memory.
- Evaluate latency, token consumption and model quality.

## Attribution & License

SearchPilot builds upon the open-source [Multi-Agent Research Assistant](https://github.com/pypi-ahmad/multi-agent-research-assistant) by Ahmad Mujtaba.

The original project's MIT License is retained. Original copyright and license notices are preserved.

Additional modifications and contributions will be documented as development progresses.

---

**SearchPilot** | Multi-Agent Systems · AI Engineering · Research Automation

Built with Python and LangGraph.