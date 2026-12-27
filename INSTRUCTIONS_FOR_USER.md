# Instructions for Running the AI Agent with MongoDB

## Prerequisites

1. **Python 3.8+** installed on your system
2. **MongoDB Atlas account** - create a free cluster at https://www.mongodb.com/atlas
3. **API keys** you'll need to obtain:
   - OpenAI API key (sign up at https://platform.openai.com/)
   - Voyage AI API key (sign up at https://voyageai.com/)

## Step 1: Install Python Packages

Open your terminal or command prompt and run:

```bash
pip install pymongo langchain langchain-openai langgraph voyageai openai
```

## Step 2: Configure API Keys

Create or modify `C:\Users\LENOVO\langchain\key_param.py` with your actual keys:

```python
# key_param.py
mongodb_uri = "mongodb+srv://username:password@cluster0.mongodb.net"
openai_api_key = "sk-your-openai-api-key-here"
voyage_api_key = "your-voyage-ai-api-key-here"
```

Replace the placeholder values with your actual API keys and MongoDB connection string.

## Step 3: Set Up MongoDB Collections

Your MongoDB database `ai_agents` needs two collections:

### `chunked_docs` collection
Documents should have these fields:
- `embedding`: 512-dimensional vector (using voyage-3-lite model)
- `body`: The documentation chunk content
- `title`: (optional) Title of the documentation chunk

Example document:
```json
{
  "title": "Backup Strategies",
  "body": "MongoDB provides several options for backing up your data...",
  "embedding": [0.123, -0.456, ...]  // 512 numbers
}
```

### `full_docs` collection
Documents should have these fields:
- `title`: Exact page title
- `body`: Full documentation page content

Example document:
```json
{
  "title": "Create a MongoDB Deployment",
  "body": "# Creating a MongoDB Deployment...\n\nTo create a MongoDB deployment, you can use...\n\n## Step 1: ...\n## Step 2: ...\n..."
}
```

## Step 4: Create Vector Search Index

Run this MongoDB command on your `ai_agents` database to create the vector search index:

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

## Step 5: Run the Agent

```bash
cd C:\Users\LENOVO\langchain
python main.py
```

## Expected Output

The agent will run two test queries:

### Query 1: "What are some best practices for data backups in MongoDB?"
- Agent analyzes the query and selects the vector search tool
- Tool performs vector search against `chunked_docs` collection
- Returns relevant documentation chunks about MongoDB backups
- Agent generates a comprehensive answer about backup best practices

### Query 2: "What did I just ask you?"
- Agent uses memory (MongoDB checkpointer) to recall the previous question
- Confirms: "You asked about backup best practices in MongoDB"
- Demonstrates short-term memory functionality

## Customizing the Agent

### Adding Your Own Queries
Modify the `main()` function at the bottom of `main.py` to add your own queries:

```python
execute_graph(app, "your-thread-id", "Your custom query here")
```

### Adding More Tools
You can add more tools by:
1. Creating a new function with `@tool` decorator
2. Adding it to the `tools` list in `main()`
3. Updating the prompt to include the new tool name

### Changing the LLM Model
Modify the `ChatOpenAI` instantiation in `main()`:
```python
llm = ChatOpenAI(openai_api_key=key_param.openai_api_key, temperature=0, model="gpt-4o-mini")
```

### Changing the Embedding Model
Modify the `generate_embedding()` function in `main.py`:
```python
embedding = embedding_model.embed(text, model="your-model-name", input_type="query").embeddings[0]
```

## Troubleshooting

### Common Issues

1. **"command not found" or module errors**
   - Ensure all packages are installed: `pip install pymongo langchain langchain-openai langgraph voyageai openai`
   - Verify Python is in your PATH

2. **"Connection refused" to MongoDB**
   - Check your `mongodb_uri` in `key_param.py`
   - Ensure your MongoDB Atlas cluster is running
   - Whitelist your IP address in MongoDB Atlas

3. **"Invalid API key" errors**
   - Verify your OpenAI API key starts with "sk-"
   - Verify your Voyage AI API key is correct
   - Check that your accounts have sufficient credits

4. **"Vector index not found" errors**
   - Ensure you've created the vector search index on `chunked_docs`
   - Verify the index name matches "vector_index"
   - Check that documents have `embedding` fields with 512 dimensions

5. **Tool not being selected by LLM**
   - Check that `tool_names` in the prompt matches your tool names
   - Verify tool functions have proper `@tool` decorator and docstrings
   - Ensure LLM model supports function calling (GPT-4o, GPT-4, etc.)

## Project Structure

```
C:\Users\LENOVO\langchain\
├── main.py          # Main agent implementation
├── key_param.py     # Configuration (API keys, connection strings)
├── requirements.txt # Python package dependencies
├── README.md        # Setup guide and usage instructions
├── PROJECT_SUMMARY.md # Comprehensive project documentation
├── MEMORY.md        # Memory tracking file
└── INSTRUCTIONS_FOR_USER.md  # This file
```

## Learning Resources

- **LangGraph documentation**: https://python.langchain.com/v0.2/docs/graphs/
- **MongoDB University AI Agents course**: https://www.mongodb.com/atlas/data-fusion/ai-agents
- **Voyage AI embeddings**: https://voyageai.com/embeddings
- **LangChain tools**: https://python.langchain.com/v0.2/modules/tools/