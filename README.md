# SearchPilot
### Multi-Agent AI Research Assistant

SearchPilot is a Python-based multi-agent research assistant built using LangGraph. It takes a research question, breaks it into smaller tasks, gathers information from multiple sources and generates a structured report with references.

I built this project to explore how multiple AI agents can work together to handle research tasks, evaluate retrieved information and improve the quality of generated responses through iterative refinement.

## Features

- **Multi-Agent Workflow:** Five specialized agents handle planning, research, evaluation, reflection and report generation.
- **Parallel Research:** Multiple research tasks run concurrently using LangGraph.
- **Multiple Data Sources:** Retrieves information from DuckDuckGo, arXiv and uploaded PDF documents.
- **Source Evaluation:** Uses rule-based heuristics to assess source authority, relevance, recency and trust.
- **Iterative Refinement:** Identifies research gaps and allows additional research within predefined execution limits.
- **Reference Generation:** Creates numbered citations linked to retrieved sources.
- **Research History:** Stores previous research sessions locally and supports follow-up questions.
- **Report Export:** Generates reports in Markdown and PDF formats.

## How It Works

The system follows a five-agent workflow coordinated through LangGraph.

```text
                  USER QUERY
                      |
                      v
                PLANNER AGENT
                      |
                      v
              PARALLEL RESEARCH
               /      |      \
             WEB    ARXIV     PDF
               \      |      /
                      |
                      v
                CRITIC AGENT
                      |
                      v
               REFLECTOR AGENT
                 /         \
          More Research    Sufficient
                |              |
                v              v
           RESEARCHER        WRITER
                |              |
                +--------------+
                               |
                               v
                        FINAL REPORT
```

### Agent Responsibilities

| Agent | Responsibility |
|---|---|
| Planner | Breaks the main query into smaller research questions. |
| Researcher | Searches and summarizes information from different sources. |
| Critic | Checks source quality, relevance and research completeness. |
| Reflector | Decides whether additional research is required or the workflow should stop. |
| Writer | Generates the final report with structured sections and references. |

The Planner creates research tasks based on the selected depth. Researcher agents execute these tasks in parallel. The Critic evaluates the collected information, and the Reflector controls the refinement loop using predefined limits. Finally, the Writer prepares the report.

## Tech Stack

| Area | Technologies |
|---|---|
| Programming Language | Python 3.11+ |
| Agent Orchestration | LangGraph |
| LLM Integration | LangChain, OpenAI-compatible APIs |
| Local Models | Ollama |
| Web Search | DuckDuckGo (ddgs) |
| Academic Research | arXiv |
| PDF Processing | PyPDF |
| Frontend | Streamlit |
| PDF Generation | FPDF2 |
| Environment Management | Python dotenv |
| Dependency Management | uv |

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

## Getting Started

### Requirements

- Python 3.11+
- Git
- Ollama
- API key for a supported reasoning model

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

Create a `.env` file in the project root using `.env.example`.

For the OpenAI-compatible backend:

```env
OPENAI_API_KEY=your_api_key
OPENAI_MODEL=gpt-4o-mini

OLLAMA_BASE_URL=http://localhost:11434
```

The application also supports an Agnes AI reasoning backend through its corresponding environment variables.

### 4. Set up the local model

```bash
ollama pull llama3.1:8b
```

Make sure Ollama is running before starting the application.

### 5. Run SearchPilot

```bash
streamlit run app.py
```

Open the application at:

`http://localhost:8521`

## Using the Application

1. Enter a research topic or question.
2. Select the research depth.
3. Configure the reasoning and local models.
4. Upload a PDF if additional reference material is required.
5. Start the research process.
6. Monitor the agents as they execute their tasks.
7. Review the research plan, sources, credibility scores and critic feedback.
8. View and export the final report.

## Engineering Decisions

A few implementation decisions were important while building this system:

- **Parallel execution:** Research subtasks are distributed across multiple researcher agents rather than processed sequentially.
- **Bounded agent loops:** The Reflector uses configured limits to prevent endless research iterations.
- **Rule-based credibility scoring:** Source assessment uses explicit heuristics, making the scoring process more transparent.
- **Programmatic references:** The reference section is assembled from retrieved source records instead of relying entirely on generated text.
- **Hybrid model usage:** Local models handle source summarization, while hosted reasoning models handle planning, critique and synthesis.
- **Persistent sessions:** Research history is stored locally so previous sessions can be revisited and extended.

## Limitations & Future Improvements

The current implementation has some areas that can be improved:

- Add a benchmark-based evaluation framework to measure research quality.
- Evaluate retrieval relevance and citation correctness.
- Introduce prompt-injection testing and stronger safety mechanisms.
- Improve execution tracing, error monitoring and debugging.
- Explore vector-based retrieval for persistent research memory.
- Measure token consumption, response latency and model performance.

## Inspiration & License

The idea and architectural direction of SearchPilot were influenced by the open-source [Multi-Agent Research Assistant](https://github.com/pypi-ahmad/multi-agent-research-assistant) by Ahmad Mujtaba.

I used it as a reference while exploring multi-agent research workflows and developed SearchPilot independently, making my own implementation and engineering decisions.

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.

---

**Developer:** Aditya Raj Singh  
**Project:** SearchPilot  
**Focus:** Python · AI Agents · LangGraph · Research Automation