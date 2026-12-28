# AI Agent with MongoDB

A LangGraph agent that answers questions about MongoDB documentation and summarizes documentation pages stored in MongoDB.

## Badges and certificates

![AI Agent Certificate](badge.png)
![Skills Certificate](Certificate-mongodb.png)

## Features

- **Documentation Q&A** — finds relevant content with MongoDB Atlas Vector Search.
- **Page summaries** — retrieves a documentation page by title.
- **Tool-using agent** — routes requests between retrieval tools and returns a final response.
- **MongoDB-backed knowledge** — reads chunked and full-page documentation from MongoDB collections.

## How it works

The agent asks the language model whether it can answer directly or needs a retrieval tool. Tool results are added to the conversation and returned to the agent to produce the final response.

```mermaid
flowchart TD
    user[User query] --> agent[Agent node]
    agent --> decision{Tool call needed?}
    decision -- No --> answer[Final answer]
    decision -- Yes --> tools[Tool node]
    tools --> qa[Question-answering tool]
    tools --> summary[Page-summarization tool]
    qa --> embedding[Generate query embedding]
    embedding --> chunks[(MongoDB chunked_docs)]
    chunks --> tools
    summary --> pages[(MongoDB full_docs)]
    pages --> tools
    tools --> agent
```

### Documentation data flow

Question answering searches the `chunked_docs` collection using a Voyage AI query embedding. Page summarization looks up a document by its exact title in `full_docs`.

```mermaid
flowchart LR
    question[User question] --> agent[LLM agent]
    agent -->|Question-answering tool| embedding[Voyage AI embedding]
    embedding -->|Vector search| chunks[(ai_agents.chunked_docs)]
    chunks -->|Relevant text| agent
    agent -->|Summarization tool: page title| pages[(ai_agents.full_docs)]
    pages -->|Page body| agent
    agent --> response[Answer or summary]
```

## Project structure

The primary files and assets are kept at the repository root:

```text
MongoDB_Build-ai-agents-skills-badge/
├── main.py                       # Agent, MongoDB retrieval tools, and LangGraph workflow
├── key_param.py                  # MongoDB and model configuration values
├── requirements.txt              # Python dependencies
├── README.md                     # Overview, setup, and architecture
├── INSTRUCTIONS_FOR_USER.md      # User setup guide
├── PROJECT_SUMMARY.md            # Project overview and outcomes
├── PROOF_OF_WORK_REPORT.md       # Project work report
├── MEMORY.md                     # Project memory notes
├── badge.png                     # Skills badge
├── Certificate-mongodb.png       # MongoDB certificate image
└── SkillsCert20261228-21-8tbmku.pdf  # Skills certificate
```

## Getting started

1. Install the dependencies:

   ```bash
   python -m pip install -r requirements.txt
   ```

2. Configure the MongoDB URI, OpenAI API key, and Voyage AI API key in `key_param.py`.
3. In the `ai_agents` database, provide the `chunked_docs` and `full_docs` collections. Configure the `vector_index` Atlas Search index on the `embedding` field in `chunked_docs`.
4. Run the agent:

   ```bash
   python main.py
   ```

Do not commit live API keys or database credentials.

## Technologies

- **LangGraph** and **LangChain** — agent workflow and tool integration.
- **MongoDB Atlas** — vector search and documentation storage.
- **Voyage AI** — query embeddings.
- **OpenAI** — language model.

## License

MIT License — see the repository for terms of use.
