# 🤖 Enterprise-AI-Agent: Autonomous LangChain Orchestration

An intelligent, multi-tool LLM agent built with LangChain's framework, implementing the ReAct (Reasoning + Acting) pattern for autonomous, multi-step task execution. This service dynamically routes queries, reasons over tool outputs, and maintains stateful conversation memory.

---

## 🧠 Architectural Context
Traditional conversational interfaces rely on static routing. This agent acts autonomously. Given a user query, it executes the ReAct loop:
* **Thinks** — Deconstructs the query into logical sub-tasks.
* **Acts** — Invokes the correct external tool (SQL databases, calculation engines).
* **Observes** — Parses the tool's raw output.
* **Responds** — Synthesizes a grounded, deterministic answer.

---

## ⚙️ Core System Architecture

**1. LangChain ReAct Agent Loop**
* Deployed a custom reasoning engine that evaluates multiple tool parameters before generating an answer, ensuring high-fidelity data retrieval without hallucination.

**2. Custom Tool Definitions & Tool-Calling**
* Modular function schemas defined for database lookup, order management, and real-time inventory queries using Python type hints for strict LLM parameter binding.

**3. Stateful Memory Persistence**
* Integrated `ConversationBufferMemory` to persist context across continuous multi-turn sessions, allowing the agent to resolve complex follow-up queries.

**4. FastAPI Backend Layer**
* Built a clean RESTful API bridging the frontend client and the LangChain reasoning engine, separating the interface from the core inference logic.

---

## 🛠️ Technology Stack

| Layer | Technology |
| :--- | :--- |
| **Agent Framework** | LangChain (Tool-Calling, ReAct) |
| **Foundation Model** | OpenAI GPT-4 / GPT-3.5-turbo |
| **Backend API** | FastAPI |
| **Database ORM** | SQLAlchemy |
| **State Management** | LangChain ConversationBufferMemory |

---

## 📌 Relevance to AI Platform Engineering
This repository serves as a practical implementation of **scalable AI platforms and intelligent applications**.
* Demonstrates the creation of **workflows involving LLMs and intelligent agents** connected to structured data.
* Proves fundamental understanding of **APIs, backend services, and distributed systems** required for modern MLOps and cloud-native deployments.
* Strictly adheres to clean code practices with robust prompt engineering and isolated service layers.

---

## 🚀 Local Execution Protocol

```bash
# 1. Install dependencies
pip install -r requirements.txt

# 2. Set environment variable
export OPENAI_API_KEY="your_openai_api_key_here"

# 3. Start the FastAPI server
python server.py

```
