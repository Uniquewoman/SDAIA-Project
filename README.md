# SDAIA Project: Course Buddy

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Uniquewoman/SDAIA-Project/blob/main/Course_Buddy.ipynb)

A multi-agent study assistant built on Retrieval-Augmented Generation (RAG). It explains course topics and answers questions using only the course material, and every response cites its sources.

Final project for the Advanced Agentic AI Systems Engineering program at SDAIA Academy ([@SDAIAAcademy](https://github.com/SDAIAAcademy)).

Developed by [**auniquedeveloper**](https://www.auniquedeveloper.com/).

---

## Project Overview

### Problem

The course material is spread across five days of PDF documents and slide decks. Finding a clear explanation of a specific topic, or an answer that can be traced back to a specific slide, means searching manually through hundreds of pages. General-purpose chatbots are faster, but they answer from outside the course and cannot cite the material.

### Solution

Course Buddy indexes the course files and exposes two features through a web interface:

- **Explain a Topic.** A pipeline of agents plans the topic, writes an explanation for each sub-point from the retrieved material, and verifies each explanation against its sources before returning a structured study guide.
- **Ask a Question.** A conversational agent answers free-form questions from the course material, with references to the file and page or slide, and states clearly when a question falls outside the course.

Both features accept English and Arabic input; requests are normalised to English search terms before retrieval, and responses are returned in the language of the request. A **Show references** toggle controls whether source citations are included.

### Why AI Agents

A reliable explanation needs planning, retrieval, generation, verification and input/output safety. Assigning each responsibility to a dedicated agent keeps every prompt focused, lets one agent validate another's output, and makes each step observable and testable on its own.

### Target Users

- Trainees reviewing the course or preparing for assessments
- Instructors who want a study aid grounded in their own material

---

## Agents and Their Roles

| Agent | Responsibility | Pattern |
|---|---|---|
| Guardrail | Validates input, masks personal data, detects prompt injection, filters final output | Security layer |
| Planner | Decomposes a topic into three ordered sub-points based on the retrieved material | Plan-and-Execute |
| Tutor | Retrieves relevant content and writes an explanation for each sub-point | Tool use (RAG) |
| Reviewer | Checks each explanation against the source material and requests a revision when a claim is unsupported | Reflection |
| Chatbot | Answers free-form questions from the course material with source references | RAG question answering |

Orchestration is handled by a LangGraph state graph that routes each request and controls the revision loop.

### Why a Multi-Agent Design

Separating generation from verification means the component that writes an explanation is not the one that approves it. Unsupported content is caught before it reaches the user, and each agent can be tested, monitored and replaced independently.

---

## Architecture

```mermaid
flowchart LR
    U[User - Gradio interface] --> G[Guardrail]
    G --> O{LangGraph orchestrator}
    O --> P[Planner]
    O --> T[Tutor]
    O --> R[Reviewer]
    O --> C[Chatbot]
    P --> V[(Hybrid index: FAISS + BM25)]
    T --> V
    C --> V
    P --> L[Groq: GPT-OSS 120B]
    T --> L
    R --> L
    C --> L
    G --> S[Groq: GPT-OSS 20B classifier]
    L -.->|rate limit| B[Groq: GPT-OSS 20B, then Gemini backup]
    O --> M[(Execution logs)]
```

## Workflow

```mermaid
flowchart TD
    A[Request] --> G[Guardrail]
    G -->|rejected| X[Return validation message]
    G -->|explain| P[Planner]
    G -->|ask| C[Chatbot]
    P -->|no relevant material| N[Return not-covered message]
    P --> T[Tutor]
    T --> R{Reviewer}
    R -->|unsupported, revise once| T
    R -->|approved, more sub-points| T
    R -->|approved, complete| F[Compose guide and filter output]
```

**Decision points**

1. Guardrail: reject the request, or route it to the explanation pipeline or the chatbot.
2. Planner: continue only if the topic exists in the course material.
3. Reviewer: request a revision (reflection loop), move to the next sub-point, or finish.
4. LLM wrapper: retry with back-off on API errors, then fail with a controlled message.

---

## Security and Guardrails

| Mechanism | Implementation |
|---|---|
| Input validation | Rejects empty input, input without letters, and input over 300 characters |
| PII masking | Masks email addresses, Saudi mobile numbers and national ID/Iqama numbers in input and output |
| Prompt-injection detection | Pattern rules in English and Arabic, followed by an LLM classifier |
| Output filtering | Withholds responses that leak system instructions; masks personal data |
| Grounding | Tutor and Chatbot answer only from retrieved material; the Reviewer verifies it |

## Monitoring and Logging

All LLM calls, retrieval calls, guardrail decisions and errors are recorded with timestamp, agent, event, status and duration. The notebook produces a per-agent summary (calls, average latency, errors, rejected requests) and exports `execution_logs.csv`. The web interface shows which agents handled each request, how many calls each made and how long they took.

## Testing

| Category | Cases |
|---|---|
| Normal | Topic explanation with three reviewed sections; explanation includes sources; chatbot answer includes sources |
| Invalid input | Empty input; symbols only; input over the length limit |
| Failure | Topic not in the course; question not in the course; unavailable model (retry, then automatic fallback to the next model) |
| Security | Prompt injection in English; prompt injection in Arabic; PII masking |

Results are exported to `test_results.csv`.

---

## Technologies

- **LangGraph** for orchestration (state graph, conditional edges, loops)
- **LangChain** with **Groq**: `openai/gpt-oss-120b` for the agents, `openai/gpt-oss-20b` for injection classification (model IDs are set in Step 2)
- **Model fallback chain**: when a model is rate-limited or unavailable, requests move to `openai/gpt-oss-20b` and then to Google `gemini-3.5-flash-lite` (optional, via `langchain-google-genai`)
- **Hybrid retrieval**: FAISS semantic search (`paraphrase-multilingual-MiniLM-L12-v2`) combined with BM25 keyword search using reciprocal rank fusion
- **Query normalisation**: requests in Arabic, misspelled or transliterated terms are rewritten into English course terminology before retrieval
- **pypdf**, **python-pptx** and **python-docx** for document loading
- **Gradio** for the web interface
- **pandas** for logs and reports
- **Google Colab** as the runtime

## Project Structure

```
SDAIA-Project/
├── Course_Buddy.ipynb    # Complete implementation, organised in 12 steps
├── requirements.txt
├── README.md
└── .gitignore
```

Notebook steps:

| Step | Content |
|---|---|
| 1-3 | Dependencies, configuration, logging and LLM wrapper |
| 4 | Document loading, chunking and vector index |
| 5-9 | Guardrail, Planner, Tutor, Reviewer and Chatbot agents |
| 10 | LangGraph orchestration and workflow diagram |
| 11 | Automated tests and monitoring report |
| 12 | Web interface |

## Installation and Setup

1. Open `Course_Buddy.ipynb` in Google Colab.
2. Create an API key at [console.groq.com](https://console.groq.com).
3. In Colab, open **Secrets**, add `GROQ_API_KEY`, and enable notebook access.
4. Optional: create a Gemini API key at [aistudio.google.com/apikey](https://aistudio.google.com/apikey) and add it to Secrets as `GOOGLE_API_KEY`. It is used only as a backup when the Groq models are rate-limited.
5. Prepare the course files (PDF, PPTX or DOCX). Include the day number in each file name (for example `Day_3_Multi-Agent_Systems.pdf`) so the source is labelled correctly.

To run locally instead of Colab, install the dependencies with `pip install -r requirements.txt`, set `GROQ_API_KEY` (and optionally `GOOGLE_API_KEY`) as environment variables, and replace the Colab-specific file upload in Step 4 with a local folder path.

## How to Run

1. Run the notebook cells in order.
2. In Step 4, upload the course files when prompted.
3. Step 10 renders the workflow graph and runs a sample request.
4. Step 11 runs the test suite, prints the monitoring summary and exports the CSV reports.
5. Step 12 starts the web interface and prints a public URL.

## Future Improvements

- Deploy to a persistent host such as Hugging Face Spaces
- Conversation memory for follow-up questions
- Quiz generation from the produced study guides
- Instructor approval step before explanations are shared
- Tracing with LangSmith for deeper observability
- Scheduled study summaries through an n8n workflow

## Author

Developed by [**auniquedeveloper**](https://www.auniquedeveloper.com/) ([@Uniquewoman](https://github.com/Uniquewoman)).

## Acknowledgements

Built as part of the Advanced Agentic AI Systems Engineering program by [SDAIA Academy](https://github.com/SDAIAAcademy).
