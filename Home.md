# Assistant Agent - Wiki Home

Welcome to the Assistant Agent documentation!

## Quick Navigation

📖 **[Main README](../Readme.md)** - Installation and quick start

### Core Documentation

1. **[Why LangChain?](./Why-LangChain.md)** - Why we chose LangChain over automation tools
2. **[Architecture](./Architecture.md)** - System design and component overview
3. **[Agent Guide](./Agent.md)** - How the intelligent agent works
4. **[Tools Guide](./Tools.md)** - Calculator, Gmail, and Knowledge Search
5. **[Memory System](./Memory.md)** - Persistent conversation history
6. **[Deployment](./Deployment.md)** - Docker setup and running
7. **[Troubleshooting](./Troubleshooting.md)** - Common issues and solutions

## Getting Started Path

**New users**:
1. [Main README](../Readme.md) - Get it running
2. [Why LangChain?](./Why-LangChain.md) - Understand the approach
3. [Architecture](./Architecture.md) - See the big picture
4. [Agent Guide](./Agent.md) - Learn how it thinks

**Having issues?** → [Troubleshooting](./Troubleshooting.md)

## Key Features

🤖 **Intelligent Agent** - Natural language understanding  
💾 **Persistent Memory** - Remembers conversations  
🛠️ **Multi-Tool** - Calculator, Email, Knowledge Search  
🐳 **Dockerized** - Easy deployment  
📡 **REST API** - FastAPI backend

## Architecture Overview

```
User → Streamlit UI → FastAPI → LangGraph Agent → Tools
                                      ↓
                                 SQLite Memory
```

**Built with**: LangChain, LangGraph, FastAPI, Streamlit, Qdrant, Docker
