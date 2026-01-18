# Memory System

## Concept

The agent remembers all conversations using SQLite-based checkpointing. Each user has their own conversation thread that persists across sessions.

## How It Works

**SQLite Checkpointing**:
- Saves to `checkpoints.db` file
- Automatically saves after each interaction
- Loads when thread_id is reused
- Survives server restarts

**Thread-Based Sessions**:
- Each user/conversation has unique `thread_id`
- Different threads = completely separate histories
- Enables multi-user support

## What Gets Saved

For each interaction:
- User messages
- Agent responses
- Tool calls and results
- Timestamps

Everything needed to resume conversation later.

## Thread Isolation

Example:
```
Thread: user_alice
├─ "My name is Alice"
├─ "What is 5*7?"
└─ "What's my name?" → "Your name is Alice"

Thread: user_bob (separate)
├─ "My name is Bob"
└─ "What's my name?" → "Your name is Bob"
```

Each thread completely isolated - no data leakage.

## Conversation Continuity

**First interaction**:
```
User: "My favorite color is blue"
Agent: "Got it! I'll remember that."
[Saved to database]
```

**Later (even after restart)**:
```
User: "What's my favorite color?"
Agent: [Loads from database] "Your favorite color is blue!"
```

## Current Limitation

The chat UI uses fixed thread_id `"simple_chat"` - all users share same history.

**Production fix**: Generate unique thread_id per user (via authentication or browser session).

## Scalability

**Current**: SQLite works for < 100 concurrent users  
**Scaling**: Replace with PostgreSQL for higher loads

## Memory Management

**Growth**: Database grows over time with message history

**Cleanup options** (future):
- Limit messages per thread (keep last N)
- Delete old threads after expiration
- Summarize old messages

