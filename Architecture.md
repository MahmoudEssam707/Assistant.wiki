# Architecture & Design

## System Overview

```
User → Streamlit UI → FastAPI → LangGraph Agent → Tools → External Services
                                      ↓
                                 SQLite Memory
```

## Why LangGraph?

LangGraph provides:
- **Built-in State Management**: Handles complex conversation flows
- **Persistent Memory**: Native checkpointing saves history automatically
- **Real-time Streaming**: Users see responses as they're generated
- **Production-Ready**: Designed for scale

Traditional agents (ReAct, OpenAI Functions) lack these out of the box.

## Request Flow

1. User sends message through chat UI
2. API receives and validates request
3. Agent analyzes message (with conversation history)
4. Agent selects and executes appropriate tool
5. Agent generates response from tool results
6. Response saved to memory and returned to user

## Core Design Principles

### Thread-Based Memory
Each user gets a unique `thread_id` that maintains their conversation history across sessions.

### Streaming Architecture
Responses stream in real-time instead of waiting for complete answer - better user experience.

### Modular Design
Clean separation between layers:
- **API** (server.py): HTTP endpoints
- **UI** (chat_ui.py): Chat interface
- **Agent** (agent/graph.py): Orchestration
- **Tools** (utils/tools.py): Actions
- **Utilities** (utils/): Shared LLM, embeddings, logging

### Tool Decorator Pattern
Tools are simple Python functions - LangChain handles integration automatically.

## Component Responsibilities

| Component | Purpose |
|-----------|---------|
| server.py | API endpoints and request handling |
| chat_ui.py | User interface and display |
| agent/graph.py | Agent flow control |
| utils/nodes.py | Agent configuration and memory |
| utils/tools.py | Tool implementations |
| utils/util.py | LLM, embeddings, logging |

## Technology Choices

**LangChain/LangGraph**: Agent framework with checkpointing  
**FastAPI**: Modern async API with auto docs  
**Streamlit**: Rapid UI development  
**SQLite**: Zero-config persistent storage  
**Qdrant**: Vector database for semantic search  
**Jina**: API-based embeddings  
**Docker**: Consistent deployment

Each chosen for simplicity, reliability, and production-readiness.