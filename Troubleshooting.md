# Troubleshooting

## Common Issues

### Agent Not Remembering

**Problem**: Agent doesn't recall previous messages

**Causes**:
- Different thread_id each request
- Missing `checkpoints.db` file
- SQLite connection error

**Solutions**:
- Ensure thread_id is consistent
- Check `checkpoints.db` exists
- Restart API: `docker compose restart api`

### Email Not Sending

**Problem**: "Error sending email" or "Authentication failed"

**Causes**:
- Wrong credentials
- Using regular password instead of App Password
- 2FA not enabled

**Solutions**:
1. Go to Google Account → Security
2. Enable 2-Step Verification
3. Generate App Password
4. Add to `.env` file:
```bash
SMTP_EMAIL=your@gmail.com
SMTP_PASSWORD=abcdefghijklmnop
```

### Qdrant Search Failing

**Problem**: "Collection not found" or no results

**Causes**:
- Collection doesn't exist
- Wrong credentials
- No data in collection

**Solutions**:
- Run `python test/test_qdrant.py` to populate
- Verify credentials in `.env`
- Check collection exists in Qdrant dashboard

### Container Connection Issues

**Problem**: UI can't connect to API

**Causes**:
- Using `localhost` instead of container name
- API not running
- Network issue

**Solutions**:
- Use `assistant-api:2024` in UI (not `localhost`)
- Check both containers running: `docker compose ps`
- Restart: `docker compose down && docker compose up -d`

### Port Already in Use

**Problem**: "bind: address already in use"

**Solutions**:
- Find and kill process: `lsof -i :2024` then `kill -9 <PID>`
- Or change ports in `docker-compose.yml`:
```yaml
ports:
  - "2025:2024"  # Use 2025 on host instead
```

### Changes Not Reflected

**Problem**: Code changes don't appear

**Solutions**:
- Check volume mount exists in `docker-compose.yml`
- Rebuild: `docker compose up -d --build`
- For `requirements.txt` changes, always rebuild

### Environment Variables Not Loaded

**Problem**: "LLM_API_KEY not found"

**Solutions**:
- Check `.env` file exists
- Verify `env_file: - .env` in `docker-compose.yml`
- Restart containers: `docker compose down && docker compose up -d`

## Debugging Steps

1. **Check logs**:
```bash
docker compose logs -f
tail -f state_logs.log
```

2. **Test components**:
```bash
python test/test_llm.py
python test/test_embed.py
python test/test_qdrant.py
```

3. **Check service health**:
```bash
curl http://localhost:2024/health
```

4. **Access container**:
```bash
docker exec -it assistant-api bash
```

## Useful Commands

```bash
# Full restart
docker compose down && docker compose up -d --build

# View resources
docker stats

# Clean Docker
docker system prune -a
```
