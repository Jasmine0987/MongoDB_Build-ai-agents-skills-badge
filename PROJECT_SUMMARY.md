# AI Agent with MongoDB - Project Summary

## Overview
Built a multi-tool AI agent that leverages MongoDB to answer questions and summarize documentation. The agent uses LangGraph for decision-making and LangChain for tool integration.

## Core Components

### 1. MongoDB Integration
- **`chunked_docs` collection**: Contains MongoDB documentation split into chunks with vector embeddings (512 dimensions using voyage-3-lite model)
- **`full_docs` collection**: Contains complete, unchunked documentation pages for summarization
- Vector search index enables semantic similarity search on the `embedding` field

### 2. Tools Built

#### `get_information_for_question_answering`
- Performs vector search against `chunked_docs` collection
- Takes user query, generates embedding, searches for top 5 most similar documents
- Returns concatenated document bodies as context for the LLM
- Uses cosine similarity via voyage-3-lite embeddings

#### `get_page_content_for_summarization`
- Queries `full_docs` collection for exact title match
- Returns full document body for summarization
- Handles "Document not found" case gracefully

### 3. Agent Architecture (LangGraph)

#### State Management
- `GraphState` class with `messages` field using `add_messages` reducer
- Messages accumulate conversation history rather than replacing

#### Graph Structure
```
START → agent → (tool calls?) → tools → agent → ...
     │                                   ↑
     └────────────────────── conditional ─────┘
     route_tools function decides:
     - "tools" if AI message has tool_calls
     - END if no tool calls (final answer)
```

#### Node Functions
- **agent node**: Invokes LLM with current messages, returns model response
- **tool node**: Extracts tool calls from last message, invokes selected tools, returns ToolMessages
- **route_tools**: Conditional router that checks for tool calls and routes accordingly

### 4. Memory Implementation
- Uses LangGraph's `MongoDBSaver` checkpointer
- Stores conversation state in MongoDB collections (`checkpoints`, `checkpoint_writes`)
- Thread ID identifies conversation sessions
- Enables recall of previous questions in follow-up queries

### 5. Prompt Engineering
- System prompt guides LLM behavior
- `tool_names` partial pre-fills available tool names
- Instructs LLM to "think step-by-step" and use tools
- Falls back to "I DON'T KNOW" if tools don't provide sufficient information

## Usage Flow

### Question Answering Workflow
1. User asks: "What are some best practices for data backups in MongoDB?"
2. Agent analyzes query and selects `get_information_for_question_answering` tool
3. Tool performs vector search, returns relevant documentation chunks
4. Agent processes results and generates comprehensive answer

### Summarization Workflow
1. User asks: "Give me a summary of the page titled Create a MongoDB Deployment"
2. Agent analyzes query and selects `get_page_content_for_summarization` tool
3. Tool looks up page by exact title match
4. Agent summarizes the full page content

### Memory Test
1. First query: "What are some best practices for data backups in MongoDB?"
2. Second query: "What did I just ask you?"
3. Agent remembers and references the previous question due to MongoDB checkpointer

## Configuration Requirements

### MongoDB Collections
```javascript
// chunked_docs sample document
{
  "_id": ObjectId(),
  "title": "Backup Strategies",
  "body": "...".,
  "embedding": [0.1, 0.2, ...]  // 512-dimensional vector
}

// full_docs sample document
{
  "_id": ObjectId(),
  "title": "Create a MongoDB Deployment",
  "body": "Full documentation page content..."
}
```

### Vector Search Index
Create on `chunked_docs` collection:
```javascript
db.chunked_docs.createVectorSearchIndex({
  "name": "vector_index",
  "definition": {
    "fields": [
      {
        "type": "vector",
        "path": "embedding",
        "dimensions": 512,
        "similarity": "cosine"
      }
    ]
  }
})
```

### API Keys needed in `key_param.py`
- `mongodb_uri`: MongoDB Atlas connection string
- `openai_api_key`: OpenAI API key starting with "sk-"
- `voyage_api_key`: Voyage AI API key

## Files Created

| File | Purpose |
|------|---------|
| `main.py` | Main agent implementation with all components |
| `key_param.py` | Configuration parameters (API keys, connection strings) |
| `requirements.txt` | Python package dependencies |
| `README.md` | Project documentation and setup guide |
| `PROJECT_SUMMARY.md` | This summary file |

## Next Steps / Enhancements

1. **Add long-term memory**: Store user preferences, past interactions across sessions
2. **Add more tools**: Database monitoring, schema validation, performance metrics
3. **Improve prompt**: Add few-shot examples, error handling, better formatting
4. **User interface**: Create web interface or CLI with better UX
5. **Batch embedding**: Generate embeddings for new documents efficiently
6. **Rate limiting**: Handle API rate limits gracefully
7. **Caching**: Cache embeddings to reduce API costs