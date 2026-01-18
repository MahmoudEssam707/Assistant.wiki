# Agent Guide

## How the Agent Works

The agent combines four components:

1. **Model (LLM)** - The "brain" that reasons
2. **Tools** - The "hands" that act
3. **System Prompt** - The "instructions"
4. **Checkpointer** - The "memory"

## The Four Components

### 1. Model - The Brain

**Purpose**: Analyzes requests and makes decisions

**Flexibility**: Works with any OpenAI-compatible API:
- OpenAI (GPT-4, GPT-3.5)
- Azure OpenAI
- Local models (Ollama, LM Studio)
- Third-party providers

Switch providers using environment variables only - no code changes.

### 2. Tools - The Hands

**Purpose**: Execute actions

Available tools:
- **Calculator**: Math operations
- **Gmail**: Send emails
- **Knowledge Search**: Semantic search in Qdrant

See [Tools Guide](./Tools.md) for details.

### 3. System Prompt - The Instructions

**Purpose**: Defines how the agent behaves

Contains:
- Agent identity and role
- Available tools and when to use them
- Behavioral rules (concise, professional, accurate)
- Examples of correct usage

The system prompt is critical - it determines how the agent thinks and when to use which tool.

### 4. Checkpointer - The Memory

**Purpose**: Saves conversations to SQLite

Features:
- Auto-saves after each interaction
- Loads history by thread_id
- Multi-threaded access for web servers

See [Memory System](./Memory.md) for details.

## Embeddings for RAG

**Jina Embeddings** converts text to vectors for semantic search:
- API-based (no local deployment needed)
- Searches Qdrant knowledge base
- 768-dimensional vectors

## Processing Flow

1. **User Input** → API receives message
2. **Memory Loads** → Previous history loaded
3. **LLM Analyzes** → Understands intent
4. **Tool Selection** → Decides if tools needed
5. **Tool Execution** → Performs action
6. **Response Generation** → Creates answer
7. **Memory Saves** → Stores for next time

**Example**: "What is 5*7?"
- LLM recognizes math
- Calls calculator_tool("5*7")
- Tool returns "35"
- LLM responds "The result is 35"
- Everything saved to memory

## Error Handling

- Tool failures return error messages to LLM
- LLM API errors trigger retries
- All errors logged to `state_logs.log`

## Performance

**Current**: Single SQLite, handles < 100 concurrent users  
**Scaling**: Replace with PostgreSQL, add Redis, load balance containers