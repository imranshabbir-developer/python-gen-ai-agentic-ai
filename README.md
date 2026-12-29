<div align="center">

# Full Stack Generative & Agentic AI with Python

**A daily coding journey from Python fundamentals to LLM apps, RAG pipelines, AI agents and MCP servers.**

![Python](https://img.shields.io/badge/Python-3.11-3776AB?style=for-the-badge&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white)
![Neo4j](https://img.shields.io/badge/Neo4j-4581C3?style=for-the-badge&logo=neo4j&logoColor=white)

![Last commit](https://img.shields.io/github/last-commit/imranshabbir-developer/python-gen-ai-agentic-ai)
![License](https://img.shields.io/badge/License-Apache_2.0-blue)
![Status](https://img.shields.io/badge/Status-In_Progress-orange)

[About](#about) • [Roadmap](#roadmap) • [Curriculum](#curriculum) • [Projects](#projects) • [Getting Started](#getting-started) • [Progress](#progress)

</div>

---

## About

This repository documents my hands-on learning, with code added day by day as I follow the course [Full Stack Generative and Agentic AI with Python](https://www.udemy.com/course/full-stack-ai-with-python/) by **Hitesh Choudhary** and **Piyush Garg**.

The goal is to build strong Python skills, understand how Large Language Models work, and use both to create real AI-powered applications.

| Sections | Lectures | Duration | Language |
|:---:|:---:|:---:|:---:|
| 33 | 256 | 32h 33m | Python |

> **Learning philosophy:** learn the concept, understand the code, implement it independently, experiment, then build something practical.

## Roadmap

```mermaid
flowchart LR
    A[Python<br/>Fundamentals] --> B[Professional<br/>Development]
    B --> C[LLM<br/>Fundamentals]
    C --> D[AI Agents<br/>and RAG]
    D --> E[LangGraph<br/>and Memory]
    E --> F[Voice and<br/>Multimodal AI]
    F --> G[Model Context<br/>Protocol]
    G --> H[Real-World<br/>Projects]
```

## Tech Stack

| Area | Tools |
|---|---|
| **Language and validation** | Python, Pydantic |
| **LLM providers and models** | OpenAI, Google Gemini, Hugging Face, Ollama |
| **AI frameworks** | LangChain, LangGraph, Mem0, MCP Python SDK |
| **Backend and queues** | FastAPI, Redis, Valkey |
| **Databases** | Vector databases, MongoDB, Neo4j |
| **DevOps** | Git, GitHub, Docker |

## Curriculum

Click a part to see its topics.

<details>
<summary><b>Part 1: Python Programming Fundamentals</b></summary>

<br/>

| # | Module | Key topics |
|:---:|---|---|
| 1 | **Introduction to Python** | Installing Python and VS Code, first program, running scripts, interactive shell, variables, basic syntax |
| 2 | **Development Environment** | Virtual environments, pip, `requirements.txt`, uv, project structure, modules and packages, namespaces, PEP 8, Zen of Python |
| 3 | **Data Types** | Mutability, object identity, numbers, strings, tuples, lists, sets, dictionaries, bytearray, datetime, Counter, deque, namedtuple |
| 4 | **Conditional Statements** | if / elif / else, nested and logical conditions, ternary operators, match-case, input validation |
| 5 | **Loops** | for, while, `range()`, `enumerate()`, `zip()`, break, continue, for-else, walrus operator |
| 6 | **Functions** | Arguments, return values, scope, `global` and `nonlocal`, lambdas, pure functions, docstrings, imports |
| 7 | **Comprehensions** | List, set, dictionary and generator comprehensions, filtering, transformation, lazy evaluation |
| 8 | **Generators and Decorators** | `yield`, `send()`, `yield from`, function wrapping, `functools.wraps`, logging and authorization decorators |
| 9 | **Object-Oriented Programming** | Classes, inheritance, composition, `super()`, MRO, static and class methods, properties, encapsulation |
| 10 | **File and Exception Handling** | try / except / else / finally, custom exceptions, file modes, context managers, safe file operations |

**Practice:** shopping cart, smart thermostat, order processing, sales report generator, custom logging system, banking application

</details>

<details>
<summary><b>Part 2: Professional Python Development</b></summary>

<br/>

| # | Module | Key topics |
|:---:|---|---|
| 11 | **Git and GitHub** | Version control, commits, push and pull, branching, merging, conflict resolution, professional workflows |
| 12 | **Pydantic and Structured Data** | Type hints, models, field validation, serialization, parsing, structured outputs for AI applications |
| 13 | **Docker and Containerization** | Images, containers, Dockerfile, volumes, Dockerized Python and AI applications, deployment fundamentals |

</details>

<details>
<summary><b>Part 3: Generative AI and LLM Fundamentals</b></summary>

<br/>

| # | Module | Key topics |
|:---:|---|---|
| 14 | **Large Language Models** | AI, ML and deep learning, how GPT generates text, tokenization, embeddings, self-attention, multi-head attention, positional encoding, Transformers, the *Attention Is All You Need* paper |
| 15 | **Prompt Engineering** | Zero-shot, one-shot, few-shot, chain-of-thought and persona prompting, system prompts, Alpaca, ChatML and LLaMA 2 formats, structured JSON outputs |
| 16 | **LLM APIs and Local Models** | OpenAI and Gemini APIs, API keys and environment variables, Hugging Face, instruction-tuned models, Ollama, serving LLMs with FastAPI |

**Practice:** tokenizer from scratch, reusable prompt templates, Gemini chat application, FastAPI LLM endpoint

</details>

<details>
<summary><b>Part 4: AI Agents and Retrieval-Augmented Generation</b></summary>

<br/>

| # | Module | Key topics |
|:---:|---|---|
| 17 | **AI Agents** | Chatbots vs agents, agent architecture, tool and function calling, decision making, agents from scratch, CLI coding agents |
| 18 | **RAG** | Document loading, chunking strategies, embeddings, vector databases, semantic search, context retrieval, complete RAG pipeline |
| 19 | **LangChain** | Document loaders, text splitters, vector stores, retrievers, prompt templates, chain-based workflows |
| 20 | **Advanced RAG** | Asynchronous processing, Redis and Valkey, message queues, background workers, FastAPI integration, performance optimization |

**Practice:** tool-calling agent, PDF question answering, knowledge base assistant, queue-based document processing

</details>

<details>
<summary><b>Part 5: LangGraph and Agent Memory</b></summary>

<br/>

| # | Module | Key topics |
|:---:|---|---|
| 21 | **LangGraph** | Nodes, edges, state management, conditional edges, stateful applications, checkpointing with MongoDB |
| 22 | **Agent Memory Systems** | Short-term, long-term, episodic and semantic memory, Mem0, vector and graph memory, Neo4j, Cypher, knowledge graphs |

**Practice:** stateful AI agent, persistent memory assistant, Neo4j graph memory agent

</details>

<details>
<summary><b>Part 6: Conversational and Multimodal AI</b></summary>

<br/>

| # | Module | Key topics |
|:---:|---|---|
| 23 | **Voice-Based AI Agents** | Speech-to-text, text-to-speech, voice agent architecture, real-time conversation workflows |
| 24 | **AI Coding Assistant** | LLM code generation, conversational and voice interfaces, tool integration, building a Cursor-like assistant |
| 25 | **Multimodal AI** | Vision-language models, image understanding, multimodal prompting, combined image and text processing |

**Practice:** conversational voice agent, Python coding assistant, image question answering

</details>

<details>
<summary><b>Part 7: Model Context Protocol (MCP)</b></summary>

<br/>

| # | Module | Key topics |
|:---:|---|---|
| 26 | **Model Context Protocol** | MCP architecture, clients and servers, tools and resources, STDIO and SSE transports, Python MCP SDK, connecting agents to MCP |

**Practice:** first Python MCP server, custom MCP tools, MCP-powered AI assistant

</details>

## Projects

Projects planned as part of this journey:

| # | Project | What it does | Main tools |
|:---:|---|---|---|
| 1 | **Tokenizer from Scratch** | Shows how text is converted into tokens | Python |
| 2 | **Local LLM Application** | Exposes a locally running model through an API | Ollama, FastAPI |
| 3 | **CLI Coding Assistant** | Helps with coding tasks from the terminal | Python, LLM APIs |
| 4 | **Document RAG Application** | Answers questions about your documents | LangChain, vector database |
| 5 | **Scalable RAG** | Processes documents asynchronously with workers | Redis, FastAPI |
| 6 | **Conversational Voice Agent** | Holds a spoken conversation with the user | STT, LLM, TTS |
| 7 | **Graph Memory Agent** | Remembers information in a knowledge graph | Neo4j, Cypher |
| 8 | **MCP-Powered Server** | Exposes tools to AI clients and agents | Python MCP SDK |

## Repository Structure

```text
python-gen-ai-agentic-ai/
├── day-1to14/      # Days 1 to 14
├── day-15/         # Day 15
├── .gitignore
├── LICENSE
└── README.md
```

A new `day-XX` folder is added as the journey continues.

## Getting Started

**1. Clone the repository**

```bash
git clone https://github.com/imranshabbir-developer/python-gen-ai-agentic-ai.git
cd python-gen-ai-agentic-ai
```

**2. Create and activate a virtual environment**

```bash
python -m venv .venv

# Windows (PowerShell)
.venv\Scripts\Activate.ps1

# Linux / macOS
source .venv/bin/activate
```

**3. Run any day's code**

```bash
python day-15/main.py
```

## Progress

**Legend:** ✅ Completed | 🚧 In progress | ⬜ Not started

| # | Module | Status | | # | Module | Status |
|:---:|---|:---:|---|:---:|---|:---:|
| 1 | Introduction to Python | ⬜ | | 14 | Large Language Models | ⬜ |
| 2 | Development Environment | ⬜ | | 15 | Prompt Engineering | ⬜ |
| 3 | Data Types | ⬜ | | 16 | LLM APIs and Local Models | ⬜ |
| 4 | Conditional Statements | ⬜ | | 17 | AI Agents | ⬜ |
| 5 | Loops | ⬜ | | 18 | RAG | ⬜ |
| 6 | Functions | ⬜ | | 19 | LangChain | ⬜ |
| 7 | Comprehensions | ⬜ | | 20 | Advanced RAG | ⬜ |
| 8 | Generators and Decorators | ⬜ | | 21 | LangGraph | ⬜ |
| 9 | Object-Oriented Programming | ⬜ | | 22 | Agent Memory Systems | ⬜ |
| 10 | File and Exception Handling | ⬜ | | 23 | Voice-Based AI Agents | ⬜ |
| 11 | Git and GitHub | ⬜ | | 24 | AI Coding Assistant | ⬜ |
| 12 | Pydantic and Structured Data | ⬜ | | 25 | Multimodal AI | ⬜ |
| 13 | Docker and Containerization | ⬜ | | 26 | Model Context Protocol | ⬜ |

## Acknowledgements

Course content and curriculum by **Hitesh Choudhary** and **Piyush Garg**. This is a personal learning repository and is not affiliated with the course or its instructors.

## License

Licensed under the [Apache License 2.0](LICENSE).

---

<div align="center">

**Built by [Imran Shabbir](https://github.com/imranshabbir-developer)**

If you find this repository useful, consider giving it a ⭐

</div>
