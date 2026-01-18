# Deployment

## Docker Setup

The system uses Docker Compose with two services:
- **API** (FastAPI) on port 2024
- **UI** (Streamlit) on port 8501

## Why Docker?

- **Consistent**: Same environment everywhere
- **Isolated**: Dependencies don't conflict
- **Simple**: One command to start everything
- **Portable**: Run anywhere Docker runs

## Key Docker Concepts

### Dockerfile

Defines the container image:
- Python 3.11 slim base
- Install system dependencies (gcc, curl)
- Install Python packages
- Copy application code
- Run as non-root user (security)
- Expose ports 2024 and 8501

### Docker Compose

Orchestrates both services:

**API Service**:
- Runs `uvicorn server:app`
- Exposes port 2024
- Loads environment from `.env`
- Auto-restarts on failure

**UI Service**:
- Runs `streamlit run chat_ui.py`
- Exposes port 8501
- Depends on API (starts second)
- Auto-restarts on failure

### Container Networking

Both services on same Docker network:
- UI connects to API using name `assistant-api:2024`
- Docker DNS resolves container names to IPs
- Internal communication, external ports exposed to host

## Running Commands

**Start**:
```bash
docker compose up -d
```

**View logs**:
```bash
docker compose logs -f
```

**Stop**:
```bash
docker compose down
```

**Rebuild after changes**:
```bash
docker compose up -d --build
```

## Environment Variables

Create `.env` file with:
```bash
LLM_API_KEY=your_key
LLM_BASE_URL=https://api.openai.com/v1
LLM_MODEL_NAME=gpt-4

JINA_EMBEDDING_API_KEY=your_key
JINA_EMBEDDING_MODEL=jina-embeddings-v2-base-en

QDRANT_BASE_URL=https://your-cluster.qdrant.io
QDRANT_API_KEY=your_key

SMTP_EMAIL=your@gmail.com
SMTP_PASSWORD=your_app_password
```

Never commit `.env` to git!

## Development vs Production

**Development** (current):
- Volume mounts (`.:/app`) for live code updates
- Logs to stdout
- Single container instances

**Production** (recommended):
- Remove volume mounts (immutable containers)
- Add health checks
- Set resource limits
- Use secrets management
- Scale with multiple containers

## Debugging

**Access container shell**:
```bash
docker exec -it assistant-api bash
```

**View logs**:
```bash
docker compose logs -f api
tail -f state_logs.log
```

**Check resources**:
```bash
docker stats
```