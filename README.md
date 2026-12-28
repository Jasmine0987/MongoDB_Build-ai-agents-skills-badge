# AI Agent with MongoDB

A multi-tool AI agent that leverages MongoDB to answer questions and summarize documentation, built with LangGraph and LangChain.

## Badges and Certificates
![AI Agent Certificate](badge.png)
[![Skills Certificate](SkillsCert20261228-21-8tbmku.pdf)](SkillsCert20261228-21-8tbmku.pdf)

## ✨ Features

- **Question Answering**: Uses vector search to find relevant MongoDB documentation
- **Document Summarization**: Retrieves full pages by title for summarization
- **Memory Capabilities**: Maintains conversation context via MongoDB checkpointer
- **Decision-Making**: LangGraph cyclical agent with tool-use capabilities

## 🏗️ Architecture

The agent uses a cyclical graph structure with conditional routing between an agent node (LLM decision-making) and tool nodes (vector search and document retrieval). MongoDB serves as both the knowledge base (via vector search) and the agent's memory (via checkpointer).

## 📊 Architecture Diagrams

### 1. Agent Workflow
```mermaid
graph TD
    user[User Query]:::agent
    start([START]):::agent
    agent_node([Agent Node]):::agent
    tool_node([Tool Node]):::tool
    vector_search([Vector Search]):::tool
    doc_retrieval([Doc Retrieval]):::tool
    end_node([END]):::agent
    decision{Route Tools}:::decision
    
    user -->|user query| start
    start -->|routes to| agent_node
    agent_node -->|decides tool| decision
    decision -- "has tool calls" -->|vector search| vector_search
    decision -- "no calls" -->|final answer| end_node
    vector_search -->|returns context| agent_node
    doc_retrieval -->|returns content| agent_node
    agent_node -->|updates state| agent_node
    
    classDef agent fill:#e1f5fe,stroke:#015797,stroke-width:2px;
    classDef tool fill:#f3e5f5,stroke:#6a1b9a,stroke-width:2px;
    classDef mongodb fill:#e8f5e9,rgba(0,128,0,0.3),stroke:#2e7d32,stroke-width:2px;
    classDef decision fill:#fff3e0,rgba(255,152,0,0.3),stroke:#ef6c00,stroke-width:2px;
```

### 2. Data Flow
```mermaid
graph LR
    user_query[User Query]:::user
    embedding[Generate Embedding]:::llm
    vector_search[Vector Search]:::llm
    doc_retrieval[Document Retrieval]:::llm
    response[LLM Response]:::output
    
    user_query -->|natural language| embedding
    embedding -->|512-dim vector| vector_search
    vector_search -->|semantic search| chunked_docs[chunked_docs Collection]
    chunked_docs -->|returns context| doc_retrieval
    doc_retrieval -->|full page content| response
    response -->|final answer| user_query
    
    classDef user fill:#e3f2fd,stroke:#1565c0,stroke-width:2px;
    classDef llm fill:#f3e5f5,stroke:#673ab7,stroke-width:2px;
    classDef collection fill:#e8f5e9,rgba(0,128,0,0.2),stroke:#2e7d32,stroke-width:2px;
    classDef output fill:#e0f7fa,rgba(0,183,216,0.3),stroke:#00bcd4,stroke-width:2px;
```

## 📁 Project Structure

```
.
├── main.py              # Agent implementation
├── key_param.py         # Configuration (API keys, connection strings)
├── README.md            # This file
├── PROJECT_SUMMARY.md   # Comprehensive project documentation
├── MEMORY.md            # Memory tracking file
├── INSTRUCTIONS_FOR_USER.md  # User guidance document
├── PROOF_OF_WORK_REPORT.md  # Proof of work documentation
└── ARCHITECTURE_DIAGRAM.md  # Architecture diagrams (Mermaid)
```

## 🛠️ Technologies

- **LangGraph**: Agent framework with cyclical graph workflows
- **LangChain**: Tool integration and LLM interaction
- **MongoDB**: Database for knowledge base and memory
- **Voyage AI**: Embedding model (voyage-3-lite, 512 dimensions)
- **OpenAI**: LLM (GPT-4o or compatible)

## 🚀 Getting Started

1. Install dependencies: `pip install pymongo langchain langgraph voyageai openai`
2. Configure API keys in `key_param.py`
3. Set up MongoDB collections (`chunked_docs`, `full_docs`)
4. Create vector search index on `chunked_docs`
5. Run: `python main.py`

## 📜 License

MIT License - feel free to use and modify for educational purposes.

---

*Generated as part of AI Agents with MongoDB skill certification practice.*
