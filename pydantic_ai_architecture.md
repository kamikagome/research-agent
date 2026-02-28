# Pydantic AI - Architecture & Design Patterns

## Architecture Overview

```
┌─────────────────────────────────────────────────────────────────┐
│                        User Application                          │
└────────────────────┬────────────────────────────────────────────┘
                     │
        ┌────────────┴────────────┐
        │                         │
        v                         v
    ┌───────────────┐      ┌──────────────────┐
    │ Agent Instance│      │  Pydantic Models │
    │               │      │  (Output/Input)  │
    │ - Model       │      │                  │
    │ - Instructions│      │ - Validation     │
    │ - Tools       │      │ - Schema Gen     │
    │ - Output Type │      │                  │
    └───────┬───────┘      └──────┬───────────┘
            │                     │
            │  Calls              │
            v                     v
        ┌─────────────────────────────────┐
        │    Agent Execution Engine       │
        │                                 │
        │ - Message Processing            │
        │ - Tool Invocation               │
        │ - Retry Logic                   │
        │ - Validation                    │
        └──────┬──────────┬───────┬───────┘
               │          │       │
        ┌──────v──┐ ┌────v──┐ ┌──v─────────┐
        │   LLM   │ │ Tools │ │Validators  │
        │         │ │       │ │            │
        │ OpenAI  │ │ @tool │ │@output_    │
        │ Claude  │ │ deco  │ │validator   │
        │ Gemini  │ │       │ │            │
        │ etc     │ │       │ │            │
        └─────────┘ └───┬───┘ └────────────┘
                        │
                        v
                  ┌──────────────┐
                  │ Dependencies │
                  │  (deps_type) │
                  │              │
                  │ - Database   │
                  │ - API Client │
                  │ - Services   │
                  │ - Config     │
                  └──────────────┘
```

---

## Core Components

### 1. Agent
The main orchestrator that manages the LLM interaction.

```python
Agent(
    model='openai:gpt-5.2',           # LLM provider:model
    deps_type=DepsType,               # Dependency injection type
    output_type=OutputType,           # Response structure
    instructions=str,                 # Static instructions
    retries=3,                        # Retry count
    system_prompt=str_or_callable,    # LLM system prompt
)
```

**Responsibilities**:
- Manages conversation flow with LLM
- Invokes tool functions
- Validates outputs
- Handles retries on errors
- Tracks usage/tokens

### 2. Tools
Functions that the LLM can call to complete tasks.

```python
@agent.tool
async def tool_name(ctx: RunContext[DepsType], arg: str) -> Result:
    """Tool description for LLM."""
    return result
```

**Key Features**:
- Type hints define JSON schema sent to LLM
- Docstrings become tool descriptions
- Can be sync or async
- Access dependencies via `ctx.deps`
- Can raise `ModelRetry` to request LLM retry

### 3. RunContext
Provides access to agent context in tools.

```python
class RunContext:
    deps: DepsType              # Injected dependencies
    usage: RunUsage             # Token/request tracking
    model: ModelSpec            # Model information
    messages: list[ModelMessage]  # Conversation history
```

### 4. Dependencies
Type-safe dependency injection for tools.

```python
@dataclass
class Deps:
    db: DatabaseConnection
    client: AsyncClient
    config: AppConfig
    
# Passed to agent run:
result = agent.run_sync('task', deps=Deps(...))

# Accessed in tools:
@agent.tool
def my_tool(ctx: RunContext[Deps]):
    ctx.deps.db.query(...)
    ctx.deps.client.get(...)
```

### 5. Output Models
Pydantic models that validate agent responses.

```python
class Output(BaseModel):
    result: str
    confidence: float = Field(ge=0.0, le=1.0)
    
agent = Agent('openai:gpt-5.2', output_type=Output)
# Agent response is automatically validated as Output
```

---

## Execution Flow

```
1. Agent Initialization
   |
   +-> Parse instructions
   +-> Register tools (generate JSON schemas)
   +-> Set output_type
   +-> Configure dependencies
   
2. User Calls agent.run(prompt, deps=...)
   |
   +-> Validate dependencies
   +-> Build initial message
   +-> Send to LLM with tools definitions
   
3. LLM Response Processing
   |
   +-> Parse LLM response
   +-> If tool call:
   |   +-> Validate tool arguments
   |   +-> Execute tool function
   |   +-> Include result in next LLM message
   |   +-> Goto 3
   +-> If text response:
       +-> Validate against output_type
       +-> If validation fails -> ModelRetry -> Goto 3
       +-> Return result to user

4. Return Result
   |
   +-> Final output (as output_type)
   +-> Usage statistics
   +-> Message history
```

---

## Design Patterns

### Pattern 1: Layered Architecture

```
┌─────────────────────────────────┐
│   Application Logic Layer       │
│  - Agent initialization         │
│  - Request handling             │
│  - Response processing          │
└─────────────────────────────────┘
                 │
┌────────────────v────────────────┐
│   Agent Abstraction Layer       │
│  - @agent.tool decorators       │
│  - @agent.system_prompt         │
│  - @agent.output_validator      │
└─────────────────────────────────┘
                 │
┌────────────────v────────────────┐
│   Core Agent Engine             │
│  - Message orchestration        │
│  - Tool invocation              │
│  - Retry logic                  │
└─────────────────────────────────┘
                 │
┌────────────────v────────────────┐
│   LLM / External Services       │
│  - OpenAI, Anthropic, Gemini    │
│  - Database, APIs, etc          │
└─────────────────────────────────┘
```

### Pattern 2: Dependency Injection

```python
# Define dependencies
@dataclass
class Deps:
    db: DatabaseConnection
    cache: RedisClient

# Inject at runtime
agent.run_sync(prompt, deps=Deps(db=db_conn, cache=redis_conn))

# Access in tools
@agent.tool
def query(ctx: RunContext[Deps], sql: str) -> list[dict]:
    return ctx.deps.db.execute(sql)
```

### Pattern 3: Validation Pipeline

```
Input Validation
  │
  └-> Tool Arguments
      │
      └-> Tool Execution
          │
          └-> Output Validation
              │
              └-> Validation Failure?
                  │
                  ├-> Yes: ModelRetry -> Request LLM Retry
                  │
                  └-> No: Return Valid Output
```

### Pattern 4: Tool Chaining

```python
# Tools automatically chain based on LLM decisions

@agent.tool
def get_user(ctx: RunContext[Deps], user_id: int) -> User:
    """Get user by ID."""
    return ctx.deps.db.get_user(user_id)

@agent.tool
def get_user_posts(ctx: RunContext[Deps], user_id: int) -> list[Post]:
    """Get posts by user."""
    return ctx.deps.db.get_posts(user_id)

# LLM can decide to:
# 1. Call get_user(123)
# 2. Use result
# 3. Call get_user_posts(123)
# 4. Return structured response
```

### Pattern 5: Multi-Agent Delegation

```python
# Sub-agent for specific task
extractor_agent = Agent(
    'openai:gpt-5.2',
    output_type=ExtractedData,
)

# Main agent delegates
@main_agent.tool
async def extract(ctx: RunContext[Deps], text: str) -> ExtractedData:
    """Extract structured data."""
    result = await extractor_agent.run(text, usage=ctx.usage)
    return result.output
```

---

## Key Design Principles

### 1. Type Safety
- Pydantic models for inputs/outputs
- Type hints on all parameters
- IDE auto-completion support
- Compile-time error detection

### 2. Dependency Injection
- Decoupled tool dependencies
- Testable tool functions
- Configurable at runtime
- Type-safe access via `ctx.deps`

### 3. Validation First
- Automatic JSON schema generation
- Output validation before returning
- `ModelRetry` for graceful error recovery
- Constraint enforcement via Pydantic

### 4. Composability
- Tools are independent functions
- Multi-agent delegation
- Toolsets for grouping
- Reusable components

### 5. Observability
- Built-in usage tracking
- Message history preservation
- Integration with logfire/OpenTelemetry
- Span support for debugging

---

## Tool Definition Decision Tree

```
Need a tool?
    │
    ├─> Yes, simple deterministic? ──> Sync tool
    │   (e.g., calculate, lookup)
    │
    ├─> Yes, I/O operation? ──> Async tool
    │   (e.g., API call, DB query)
    │
    ├─> Yes, needs validation? ──> Raise ModelRetry
    │   (e.g., constraint check)
    │
    ├─> Yes, returns complex data? ──> Use Pydantic model
    │   (e.g., User, SearchResults)
    │
    └─> Need to chain with other? ──> Use run() delegation
        tools? (multi-agent)
```

---

## Common Agent Architectures

### 1. Simple Agent
Single agent, multiple tools

```
┌─────────────────┐
│   Main Agent    │
├─────────────────┤
│ - tool_1        │
│ - tool_2        │
│ - tool_3        │
└────────┬────────┘
         │
    ┌────┴────┐
    v         v
Database    API
```

### 2. Hierarchical Multi-Agent
Main agent delegates to specialists

```
┌──────────────────┐
│   Main Agent     │
├──────────────────┤
│ Orchestration    │
└────┬─────┬───────┘
     │     │
     v     v
┌──────┐ ┌──────────┐
│ Ext  │ │ Analyst  │
│ Agent│ │ Agent    │
└──────┘ └──────────┘
```

### 3. Pipeline Multi-Agent
Sequential agent processing

```
┌─────────┐    ┌─────────┐    ┌─────────┐
│ Extract │───>│ Validate│───>│ Format  │
│ Agent   │    │ Agent   │    │ Agent   │
└─────────┘    └─────────┘    └─────────┘
```

---

## Error Handling Strategy

```python
# Tool-level validation
@agent.tool
def tool(ctx: RunContext[Deps], value: int) -> str:
    if not valid(value):
        raise ModelRetry("Invalid value, try again")
    return result

# Output-level validation
@agent.output_validator
async def validate(ctx: RunContext[Deps], output: Model) -> Model:
    if not valid(output):
        raise ModelRetry("Output doesn't meet requirements")
    return output

# Flow:
Tool raises ModelRetry
    │
    └-> Agent catches
        │
        └-> Tells LLM about error
            │
            └-> LLM tries different approach
                │
                └-> Calls tool again or returns different output
```

---

## Performance Considerations

### Token Efficiency
- Tool docstrings should be concise
- Use brief, clear parameter descriptions
- Avoid redundant instructions

### Latency Optimization
- Use async tools for I/O operations
- Batch database queries when possible
- Cache frequent lookups in deps

### Cost Management
- Use cheaper models for simple tasks
- Track usage via `RunUsage`
- Implement token limits

```python
from pydantic_ai import UsageLimits

usage_limits = UsageLimits(
    request_limit=10,  # Max 10 API calls
    tokens=10000,      # Max 10k tokens
)

result = agent.run(
    prompt,
    deps=deps,
    usage_limits=usage_limits
)
```

---

## Testing Patterns

### Unit Test Pattern
```python
def test_tool():
    deps = TestDeps(db=MockDB())
    ctx = RunContext(deps=deps, ...)
    result = my_tool(ctx, arg='test')
    assert result == expected
```

### Agent Test Pattern
```python
async def test_agent():
    deps = TestDeps()
    result = await agent.run('test prompt', deps=deps)
    assert isinstance(result.output, ExpectedOutput)
    assert result.output.field == expected_value
```

### Mock Tool Pattern
```python
# Create agent with mock tools
mock_agent = Agent(
    'openai:gpt-5.2',
    deps_type=Deps,
)

@mock_agent.tool
def mock_tool(ctx: RunContext[Deps], arg: str) -> str:
    return 'mock result'

result = mock_agent.run_sync('test', deps=deps)
```

---

## Best Practices

1. **Tool Design**
   - Keep tools focused and single-purpose
   - Use clear, descriptive names
   - Include comprehensive docstrings
   - Validate inputs and raise `ModelRetry` on errors

2. **Dependency Management**
   - Use dataclasses or Pydantic models for deps
   - Inject services, not implementations
   - Make deps immutable when possible

3. **Output Validation**
   - Always define `output_type`
   - Use Pydantic constraints (Field, Annotated)
   - Implement output validators for complex rules

4. **Error Handling**
   - Raise `ModelRetry` for validation errors
   - Provide helpful error messages
   - Allow LLM to self-correct

5. **Performance**
   - Use async for I/O operations
   - Batch database queries
   - Implement caching strategically

6. **Observability**
   - Use logfire for tracing
   - Track usage metrics
   - Preserve message history for analysis

