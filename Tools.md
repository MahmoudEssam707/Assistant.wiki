# Tools Guide

## What Are Tools?

Tools give the agent abilities to perform actions beyond just conversation. Each tool is a function the LLM can call when needed.

## The Three Tools

### 1. Calculator Tool

**Purpose**: Evaluate mathematical expressions

**Flow**:
1. User: "What is 5 * 7?"
2. Agent recognizes math question
3. Calls `calculator_tool("5 * 7")`
4. Tool evaluates → "35"
5. Agent: "The result is 35"

**Supports**: Arithmetic (+, -, *, /), exponents (**), functions (max, min, abs)

### 2. Gmail Tool

**Purpose**: Send emails via Gmail SMTP

**Flow**:
1. User: "Email john@example.com about the meeting"
2. Agent extracts recipient, subject, body
3. Agent composes professional email
4. Calls `gmail_send_tool(...)` 
5. Email sent via SMTP

**Requires**:
- Gmail with 2FA enabled
- App Password (not regular password)
- SMTP credentials in `.env`

### 3. Knowledge Search (RAG)

**Purpose**: Search programming knowledge using semantic similarity

**Flow**:
1. User: "What is a list comprehension?"
2. Agent recognizes knowledge question
3. Calls `search_in_knowledge("list comprehension")`
4. Tool converts query to vector (Jina)
5. Searches Qdrant for similar documents
6. Returns most relevant content
7. Agent synthesizes answer from content

## What is RAG?

**RAG = Retrieval-Augmented Generation**

Three steps:
1. **Retrieval**: Search knowledge base
2. **Augmentation**: Add content to LLM context
3. **Generation**: LLM creates answer using retrieved info

**Why "Agentic" RAG?**
- Agent decides WHEN to search (not every query)
- Agent formulates better search queries
- Agent can search multiple times
- Agent reasons over results instead of just returning them

## Qdrant & Jina

**Qdrant**: Vector database for similarity search  
**Jina**: Converts text to 768-dimensional vectors

**Important**: Use same embedding model for both adding documents and searching.

## Adding New Tools

Simple process:
1. Write function with `@tool` decorator
2. Add to tools list
3. Describe in system prompt
4. Test

Example:
```python
@tool
def weather_tool(city: str) -> str:
    \"\"\"Get weather for a city.\"\"\"
    # Implementation
    return result
```