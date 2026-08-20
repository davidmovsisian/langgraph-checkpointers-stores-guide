# LangGraph Checkpointers and Stores: Comprehensive Guide

## Table of Contents
1. [Introduction](#introduction)
2. [Checkpointers](#checkpointers)
3. [Stores](#stores)
4. [Key Differences](#key-differences)
5. [Architecture](#architecture)
6. [Best Practices](#best-practices)
7. [Use Cases](#use-cases)

---

## Introduction

LangGraph provides two core persistence mechanisms for building stateful, long-running applications:

1. **Checkpointers**: Thread-level state persistence (short-term memory)
2. **Stores**: Cross-thread persistent storage (long-term memory)

Together, they enable fault tolerance, human-in-the-loop workflows, and sophisticated memory management for AI agents.

---

## Checkpointers

### What are Checkpointers?

Checkpointers save snapshots of your graph's state at each super-step, organized into **threads**. A thread represents a unique conversation or workflow session identified by a `thread_id`.

### Key Capabilities

#### 1. **Human-in-the-Loop Workflows**
- Pause execution at any checkpoint
- Allow human inspection/feedback
- Resume execution with modified state

#### 2. **State Persistence**
- Automatically save graph state after each node execution
- Thread-based isolation of different conversations/sessions
- Full history of all checkpoints

#### 3. **Time Travel & Debugging**
- Replay execution from any previous checkpoint
- Fork workflows at decision points
- Debug by inspecting state at specific steps

#### 4. **Fault Tolerance**
- Automatically resume from the last successful checkpoint
- No need to restart entire workflows
- Persists partial writes even if some nodes fail

#### 5. **Pending Writes**
- Tracks which nodes completed at each step
- Handles concurrent node execution
- Ensures data consistency

### Checkpointer Backends

| Backend | Use Case | Pros | Cons |
|---------|----------|------|------|
| **InMemorySaver** | Development/Testing | Fast, no setup | Data lost on restart |
| **SqliteSaver** | Local persistence | Simple file-based | Not concurrent |
| **PostgresSaver** | Production | Scalable, ACID | Requires DB setup |
| **MongoDBSaver** | Production | Flexible schema | More complex |
| **RedisCheckpointer** | High-performance | Fast, distributed | In-memory |
| **DynamoDBSaver** | AWS environments | Managed service | AWS-specific |

### Core Concepts

```python
# Checkpointer Structure
CheckpointMetadata:
  - checkpoint_id: Unique identifier
  - thread_id: Session identifier
  - ts_created: Creation timestamp
  - ts_updated: Last update timestamp
  
CheckpointTuple:
  - checkpoint_id: str
  - parent_checkpoint_id: Optional[str]
  - values: Dict[str, Any]  # Node states
  - metadata: CheckpointMetadata
  - pending_writes: List[PendingWrite]  # Incomplete writes
```

### Threading Model

Each thread is an independent execution context:
- Represents a unique conversation, user session, or workflow instance
- Has its own checkpoint history
- Can be resumed independently
- Multiple threads can exist simultaneously

```python
# Example: Multiple threads
thread_id_user_1 = "user-alice-session-001"
thread_id_user_2 = "user-bob-session-001"

# Each maintains separate state and history
```

### Checkpointer API

**Main Methods:**
- `put(checkpoint)`: Save a checkpoint
- `get_tuple(thread_id, checkpoint_id)`: Retrieve specific checkpoint
- `list(thread_id, limit, before)`: List checkpoints for a thread

**Advanced:**
- `get_pending_writes(thread_id, checkpoint_id)`: Get incomplete writes
- `put_writes(thread_id, checkpoint_id, writes)`: Persist partial writes

---

## Stores

### What are Stores?

Stores provide **cross-thread persistent storage** for arbitrary key-value data, enabling long-term memory that spans multiple conversations and sessions.

### Key Concepts

#### Namespace Structure
```python
# Stores organize data hierarchically
namespace: Tuple[str, ...]  # e.g., ("user:123", "preferences")
key: str                     # e.g., "favorite_color"
value: Dict[str, Any]        # e.g., {"color": "blue", "updated": "2024-01-15"}
```

#### Memory Item Structure
```python
StoredItem:
  - namespace: Tuple[str, ...]
  - key: str
  - value: Dict[str, Any]
  - created_at: datetime
  - updated_at: datetime
```

### Store Backends

| Backend | Use Case | Features |
|---------|----------|----------|
| **InMemoryStore** | Development | Fast, simple |
| **PostgresStore** | Production | ACID, relational |
| **MongoDBStore** | Production | Flexible schema |
| **RedisStore** | High-speed | Caching, distributed |
| **UpstashStore** | Serverless | HTTP-based, no setup |

### Core Operations

#### 1. **Put (Store Data)**
```python
store.put(namespace, key, value)
# Save or update data
```

#### 2. **Get (Retrieve Data)**
```python
item = store.get(namespace, key)
# Retrieve a single item
```

#### 3. **Search (Find Data)**
```python
items = store.search(namespace, query=None, limit=10)
# Find items in a namespace with optional semantic search
```

#### 4. **Delete (Remove Data)**
```python
store.delete(namespace, key)
# Remove an item
```

#### 5. **Semantic Search (With Embeddings)**
```python
items = store.search(namespace, query="user likes pizza", limit=5)
# Find semantically similar items (requires embeddings)
```

### Namespace Patterns

#### By User
```python
("users", "alice")  # Alice's data
("users", "bob")    # Bob's data
```

#### By Type
```python
("user:123", "preferences")    # User 123's preferences
("user:123", "conversation_history")  # Conversation history
("user:123", "documents")      # Stored documents
```

#### Hierarchical
```python
("org:acme", "team:engineering", "documents")
("org:acme", "team:sales", "documents")
```

---

## Key Differences

### Checkpointers vs Stores

| Aspect | Checkpointers | Stores |
|--------|---------------|--------|
| **Scope** | Thread-level | Cross-thread |
| **Lifetime** | Session-specific | Persistent across sessions |
| **Data Type** | Graph state snapshots | Arbitrary key-value data |
| **Access** | By thread_id | By namespace + key |
| **Use Case** | Conversation continuity | User preferences, knowledge |
| **History** | Full checkpoint history | Current value (versioning optional) |
| **Typical Data** | "What happened?" | "What do we know?" |

### Complementary Nature

```
Graph Execution Timeline:
┌─────────────────────────────────────────────┐
│  Thread A (Conversation 1)                  │
│  ├─ Checkpoint 1 (Checkpointer)            │
│  ├─ Checkpoint 2 (Checkpointer)            │
│  └─ Checkpoint 3 (Checkpointer)            │
└─────────────────────────────────────────────┘
    │
    ├─→ Reads/Writes to Store
    │   ├─ User preferences (Store)
    │   ├─ Knowledge base (Store)
    │   └─ Previous facts (Store)
    │
    └─→ Uses extracted info for execution

┌─────────────────────────────────────────────┐
│  Thread B (Conversation 2)                  │
│  ├─ Checkpoint 1 (Checkpointer)            │
│  ├─ Checkpoint 2 (Checkpointer)            │
│  └─ Checkpoint 3 (Checkpointer)            │
└─────────────────────────────────────────────┘
    │
    └─→ Also accesses same Store data
```

---

## Architecture

### Integration Pattern

```
┌─────────────────────────────────┐
│      LangGraph Application      │
└──────────────┬──────────────────┘
               │
        ┌──────┴─────┐
        │             │
        ▼             ▼
   ┌────────┐   ┌─────────────┐
   │ Graph  │   │ Node Logic  │
   └────┬───┘   └─────────────┘
        │
   ┌────┴──────────────────────┐
   │  get_graph().compile()    │
   │  with_checkpointer(cp)    │
   │  with_store(store)        │
   └────┬──────────────────────┘
        │
        ├──────────────────┬────────────────┐
        │                  │                │
        ▼                  ▼                ▼
   ┌──────────┐     ┌──────────┐     ┌──────────┐
   │Checkpoint│     │  Store   │     │Config    │
   │          │     │          │     │(thread_id│
   │• Thread  │     │• Users   │     │ etc)     │
   │• History │     │• Prefs   │     │          │
   │• State   │     │• Memory  │     │          │
   └──────────┘     └──────────┘     └──────────┘
        │                  │
        └──────────┬───────┘
                   │
            ┌──────▼───────┐
            │invoke(input) │
            └──────────────┘
```

### Data Flow

```
User Input
   │
   ▼
┌─────────────────────────────┐
│  Load Checkpoint (if exists)│◄─── Checkpointer
│  Thread-specific state      │
└──────────┬──────────────────┘
           │
           ▼
┌─────────────────────────────┐
│  Node Execution             │
│  1. Fetch from Store        │◄─── Store
│  2. Process                 │
│  3. Update Store if needed  │
│  4. Create new state        │
└──────────┬──────────────────┘
           │
           ▼
┌─────────────────────────────┐
│  Save Checkpoint            │───► Checkpointer
│  Store execution state      │
└─────────────────────────────┘
           │
           ▼
        Output
```

---

## Best Practices

### 1. Checkpointer Selection

```python
# Development: Use InMemorySaver
from langgraph.checkpoint.memory import InMemorySaver
checkpointer = InMemorySaver()

# Production: Use persistent backend
from langgraph.checkpoint.postgres import PostgresSaver
checkpointer = PostgresSaver(
    conn_string="postgresql://user:pass@localhost/langgraph"
)
```

### 2. Thread ID Management

```python
# Use meaningful, unique identifiers
thread_id = f"user-{user_id}-session-{session_id}"

# Or use UUID
import uuid
thread_id = str(uuid.uuid4())

# Never reuse thread_ids unless resuming
config = {"configurable": {"thread_id": thread_id}}
```

### 3. Store Namespace Conventions

```python
# Clear, hierarchical naming
user_namespace = (f"user:{user_id}", "profile")
preference_namespace = (f"user:{user_id}", "preferences")
knowledge_namespace = (f"user:{user_id}", "documents")

# Query-friendly patterns
(org_id, "settings")
(org_id, "team", team_id, "documents")
```

### 4. Separation of Concerns

```python
# DON'T: Mix state and long-term knowledge
checkpoint_state = {
    "messages": [...],
    "user_preferences": {...},  # ❌ Should be in Store
}

# DO: Use checkpointer for state, store for knowledge
checkpoint_state = {"messages": [...], "current_topic": "..."}
# Load preferences from Store when needed
user_prefs = store.get((f"user:{user_id}", "preferences"), "all")
```

### 5. Error Handling

```python
# Always handle missing data gracefully
def get_user_memory(store, user_id, memory_key):
    try:
        item = store.get((f"user:{user_id}", "memories"), memory_key)
        return item.value if item else {}
    except Exception as e:
        logger.error(f"Failed to retrieve memory: {e}")
        return {}
```

### 6. Resuming Workflows

```python
# Resume from specific checkpoint
config = {
    "configurable": {
        "thread_id": existing_thread_id,
        "checkpoint_id": checkpoint_id  # Optional: resume from specific point
    }
}
result = graph.invoke(input, config)
```

### 7. Cleanup and Maintenance

```python
# Implement cleanup for old checkpoints
def cleanup_old_checkpoints(checkpointer, thread_id, days_old=30):
    import datetime
    cutoff = datetime.datetime.now() - datetime.timedelta(days=days_old)
    # Implementation depends on checkpointer backend
    pass

# Implement cleanup for stale store data
def cleanup_expired_memories(store, namespace, max_age_days=90):
    import datetime
    items = store.search(namespace)
    cutoff = datetime.datetime.now() - datetime.timedelta(days=max_age_days)
    for item in items:
        if item.updated_at < cutoff:
            store.delete(namespace, item.key)
```

---

## Use Cases

### 1. Multi-Turn Conversational Agent
```python
# Use Case: Customer support chatbot
# Checkpointer: Track conversation history, current state
# Store: User profile, ticket history, known issues

config = {"configurable": {"thread_id": f"customer-{customer_id}"}}
for user_message in conversation:
    response = graph.invoke({"message": user_message}, config)
    # Checkpointer maintains: messages, reasoning, decisions
    # Store maintains: customer profile, preferences, history
```

### 2. Workflow Automation with Human Review
```python
# Use Case: Document approval workflow
# Checkpointer: Track document through workflow stages
# Store: Template library, approval history, compliance rules

# Pause at review stage (human-in-the-loop)
state = graph.get_state(config)
send_for_review(state["document"])

# Human reviews, provides feedback
human_feedback = receive_feedback()

# Resume with feedback
updated_input = {"action": "proceed_with_feedback", "feedback": human_feedback}
graph.invoke(updated_input, config)
```

### 3. Knowledge-Driven Agent
```python
# Use Case: Research assistant
# Checkpointer: Current research state, query history
# Store: Research documents, fact database, source references

# Store: Index all documents
for doc in documents:
    store.put(
        ("research", "documents"),
        doc.id,
        {"title": doc.title, "content": doc.content}
    )

# Checkpointer: Track research progress
config = {"configurable": {"thread_id": f"research-{research_id}"}}
result = graph.invoke({"query": user_query}, config)
# Agent can search store for relevant documents, maintain thread-local state
```

### 4. Multi-Session User Agent
```python
# Use Case: Personal AI assistant
# Checkpointer: Per-session state, immediate context
# Store: Long-term preferences, learned behaviors, user interests

# Multiple sessions, same user
config_session_1 = {"configurable": {"thread_id": "user-alice-morning"}}
config_session_2 = {"configurable": {"thread_id": "user-alice-evening"}}

# Each session has independent state (checkpointer)
# Both sessions access same user knowledge (store)
graph.invoke(input, config_session_1)
graph.invoke(input, config_session_2)
```

### 5. Error Recovery and Retry
```python
# Use Case: Resilient data processing pipeline
# Checkpointer: Track processing progress, failed items
# Store: Retry policies, error patterns, success statistics

# Process batch with automatic resumption
config = {"configurable": {"thread_id": f"batch-{batch_id}"}}
try:
    result = graph.invoke(items, config)
except Exception as e:
    # Automatically resume from last successful checkpoint
    result = graph.invoke(items, config)  # Continues where it left off
```

---

## Summary

| Feature | Checkpointer | Store |
|---------|--------------|-------|
| **Scope** | Thread (session) | Global |
| **Data** | Graph state | Knowledge/metadata |
| **Timeline** | Moment-by-moment | Persistent |
| **Access** | Via thread_id | Via namespace+key |
| **Use** | Continuity, history | Long-term memory |
| **Pattern** | "What's happening?" | "What do we know?" |

Both are essential for building sophisticated, stateful AI applications that can handle complex, long-running workflows with fault tolerance and rich memory capabilities.
