# Pydantic AI - Quick Cheat Sheet

## Basic Syntax

### Create an Agent
```python
from pydantic_ai import Agent
from pydantic import BaseModel

# Simple agent
agent = Agent('openai:gpt-5.2')

# Agent with output type
class Output(BaseModel):
    answer: str
agent = Agent('openai:gpt-5.2', output_type=Output)

# Agent with dependencies
agent = Agent('openai:gpt-5.2', deps_type=Deps)

# Agent with everything
agent = Agent(
    'openai:gpt-5.2',
    deps_type=Deps,
    output_type=Output,
    instructions='Be helpful',
    retries=3
)
```

### Run an Agent
```python
# Synchronous
result = agent.run_sync('prompt')
result = agent.run_sync('prompt', deps=deps)

# Asynchronous
result = await agent.run('prompt')
result = await agent.run('prompt', deps=deps)

# Streaming
async with agent.run_stream('prompt') as response:
    async for text in response.stream_output():
        print(text)
```

### Define a Tool
```python
@agent.tool
def simple_tool(ctx: RunContext[None], arg: str) -> str:
    """Tool description."""
    return f"Result: {arg}"

@agent.tool
async def async_tool(ctx: RunContext[Deps], arg: str) -> str:
    """Tool description."""
    result = await ctx.deps.client.get(f'/api/{arg}')
    return result.text

@agent.tool
def tool_with_deps(ctx: RunContext[Deps], arg: int) -> dict:
    """Tool with access to dependencies."""
    return ctx.deps.db.query(f'SELECT * WHERE id={arg}')
```

### Define Dependencies
```python
from dataclasses import dataclass

@dataclass
class Deps:
    db: DatabaseConnection
    client: AsyncClient
    api_key: str = 'default'

# Pass to agent
result = agent.run_sync('task', deps=Deps(db=db, client=client))

# Access in tool
@agent.tool
def my_tool(ctx: RunContext[Deps]):
    ctx.deps.db.query(...)
    ctx.deps.client.get(...)
```

### Define Output Type
```python
from pydantic import BaseModel, Field

class Output(BaseModel):
    answer: str
    confidence: float = Field(ge=0.0, le=1.0)
    explanation: str = Field(description='Why this answer')

class Success(BaseModel):
    result: str

class Error(BaseModel):
    error_message: str

Response = Success | Error  # Union type
agent = Agent('openai:gpt-5.2', output_type=Response)
```

## Decorators

### @agent.tool
Register a function as an LLM-callable tool
```python
@agent.tool
async def tool_name(ctx: RunContext[Deps], param: str) -> Result:
    """Description shown to LLM."""
    return result
```

### @agent.system_prompt
Set/override the LLM system prompt
```python
@agent.system_prompt
async def system_prompt(ctx: RunContext[Deps]) -> str:
    return f"Help {ctx.deps.user_name}"

# Or without context
@agent.system_prompt
def system_prompt() -> str:
    return "You are helpful"
```

### @agent.instructions
Add dynamic instructions
```python
@agent.instructions
async def add_instructions(ctx: RunContext[Deps]) -> str:
    return f"Today is {datetime.now().date()}"
```

### @agent.output_validator
Validate/transform agent output
```python
@agent.output_validator
async def validate_output(ctx: RunContext[Deps], output: Output) -> Output:
    if len(output.answer) < 10:
        raise ModelRetry("Answer too short")
    return output
```

## Key Classes

### Agent
Main agent orchestrator
```python
Agent(
    model: str,                    # 'openai:gpt-5.2'
    deps_type: Type = None,        # Dependency class
    output_type: Type = None,      # Output model
    instructions: str = None,      # Static instructions
    system_prompt: str = None,     # Static system prompt
    retries: int = 1,              # Retry count
)
```

### RunContext
Available in tools and decorators
```python
class RunContext:
    deps: DepsType                 # Injected dependencies
    usage: RunUsage                # Token/request tracking
    model: ModelSpec               # Model info
    messages: list[ModelMessage]   # Message history
```

### ModelRetry
Signal error to LLM for retry
```python
@agent.tool
def tool(ctx: RunContext[Deps], value: int) -> str:
    if not (0 <= value <= 100):
        raise ModelRetry("Value must be 0-100")
    return "valid"
```

## Common Patterns

### Single Tool
```python
agent = Agent('openai:gpt-5.2')

@agent.tool
def get_user(ctx: RunContext[None], user_id: int) -> dict:
    """Get user information."""
    return db.get_user(user_id)

result = agent.run_sync('Get user 42')
```

### Multiple Tools
```python
@agent.tool
def get_user(ctx: RunContext[Deps], user_id: int) -> dict:
    return ctx.deps.db.get_user(user_id)

@agent.tool
def get_posts(ctx: RunContext[Deps], user_id: int) -> list:
    return ctx.deps.db.get_posts(user_id)

# Agent chains them automatically
result = agent.run_sync('Get user 42 and their posts', deps=deps)
```

### Structured Output
```python
class SearchResult(BaseModel):
    title: str
    url: str
    relevance: float

agent = Agent('openai:gpt-5.2', output_type=SearchResult)
result = agent.run_sync('Search for Python')
print(result.output.title)
print(result.output.url)
```

### Multiple Output Types
```python
class Success(BaseModel):
    result: str

class Error(BaseModel):
    error: str

Response = Success | Error
agent = Agent('openai:gpt-5.2', output_type=Response)

result = agent.run_sync('task')
if isinstance(result.output, Success):
    print(result.output.result)
else:
    print(result.output.error)
```

### Dependency Injection
```python
@dataclass
class Deps:
    db: DatabaseConnection

@agent.tool
def query(ctx: RunContext[Deps], sql: str) -> list:
    return ctx.deps.db.execute(sql)

result = agent.run_sync(
    'Query users',
    deps=Deps(db=db_connection)
)
```

### Validation
```python
@agent.output_validator
async def validate(ctx: RunContext[Deps], output: Output) -> Output:
    if not output.is_valid():
        raise ModelRetry("Invalid output")
    return output

# Tool-level validation
@agent.tool
def validate_email(ctx: RunContext[Deps], email: str) -> str:
    if '@' not in email:
        raise ModelRetry("Invalid email")
    return "valid"
```

## Supported Models

```
OpenAI:
  'openai:gpt-4o'
  'openai:gpt-4-turbo'
  'openai:gpt-3.5-turbo'
  'openai:gpt-5.2'

Anthropic:
  'anthropic:claude-opus'
  'anthropic:claude-sonnet'
  'anthropic:claude-haiku'

Google:
  'google-gla:gemini-pro'
  'google-gla:gemini-flash'

Other:
  'groq:llama-70b'
  'mistral:large'
  'cohere:command'
  'ollama:model-name'
```

## Result Object

```python
result = agent.run_sync('prompt', deps=deps)

# Properties
result.output              # The response (typed)
result.all_messages()      # All messages in conversation
result.messages()          # Agent response messages
result.new_messages()      # New messages from this run
result.usage()             # Usage statistics
result.timestamp()         # When response was created
result.finish_reason       # Why agent stopped
```

## Usage Tracking

```python
from pydantic_ai import RunUsage, UsageLimits

# Track usage
usage = RunUsage()
result = agent.run_sync('prompt', usage=usage)
print(f"Requests: {usage.requests}")
print(f"Tokens: {usage.tokens}")

# Set limits
limits = UsageLimits(
    request_limit=10,      # Max API calls
    tokens=10000           # Max tokens
)
result = agent.run_sync(
    'prompt',
    usage_limits=limits
)
```

## Error Handling

```python
from pydantic_ai import ModelRetry

# Signal LLM to retry
@agent.tool
def validate(ctx: RunContext[Deps], value: int) -> str:
    if not valid(value):
        raise ModelRetry("Invalid, try different approach")
    return "valid"

# Output validation
@agent.output_validator
async def validate_output(ctx: RunContext[Deps], output: Output) -> Output:
    if not meets_requirements(output):
        raise ModelRetry("Output doesn't meet requirements")
    return output
```

## Advanced Features

### Message History (Conversation)
```python
from pydantic_ai import ModelMessage

messages: list[ModelMessage] | None = None

# First turn
result1 = agent.run_sync('Hello')

# Second turn with history
messages = result1.all_messages()
result2 = agent.run_sync('Follow up', message_history=messages)
```

### Sub-Agent Delegation
```python
extractor = Agent('openai:gpt-5.2', output_type=ExtractedData)

@main_agent.tool
async def extract(ctx: RunContext[Deps], text: str) -> ExtractedData:
    result = await extractor.run(text, usage=ctx.usage)
    return result.output
```

### Streaming
```python
async with agent.run_stream('Write poem') as response:
    # Stream text chunks
    async for text in response.stream_output():
        print(text, end='', flush=True)

    # Or get final output
    output = await response.get_output()
```

## Type Hints for Tools

```python
from typing import Literal, Annotated
from annotated_types import MinLen, MaxLen, Gt, Lt

# Literal for constrained values
@agent.tool
def tool(ctx: RunContext[None], status: Literal['yes', 'no']) -> str:
    return f"Status: {status}"

# Annotated for constraints
@agent.tool
def tool(ctx: RunContext[None], value: Annotated[int, Gt(0), Lt(100)]) -> str:
    return f"Valid: {value}"

# Pydantic Field for detailed constraints
from pydantic import Field, BaseModel

class Input(BaseModel):
    value: int = Field(gt=0, lt=100, description="Must be 0-100")
```

## File Paths Reference

From analyzed repository (`/tmp/pydantic-ai-repo/examples/`):
- `bank_support.py` - Structured output, database
- `weather_agent.py` - Multiple tools, HTTP client
- `data_analyst.py` - State management, SQL
- `flight_booking.py` - Multi-agent, validation
- `roulette_wheel.py` - Simple tool, streaming
- `rag.py` - Vector search, embeddings
- `sql_gen.py` - Database validation
- `chat_app.py` - Message history, FastAPI

## Quick Comparison

| Need | Solution |
|------|----------|
| Simple task | `agent.run_sync('prompt')` |
| Structured output | `output_type=MyModel` |
| Tool | `@agent.tool` decorator |
| Dependencies | `deps_type=Deps` |
| Validation | `@agent.output_validator` |
| Error handling | `raise ModelRetry(msg)` |
| Async I/O | `async def tool(...)` |
| Multiple outputs | Union types (`Type1 \| Type2`) |
| Streaming | `agent.run_stream()` |
| Conversation | `message_history=msgs` |

## Common Gotchas

1. **First parameter is always `ctx`**
   ```python
   # Wrong
   @agent.tool
   def tool(value: int) -> str:
       return str(value)
   
   # Right
   @agent.tool
   def tool(ctx: RunContext[None], value: int) -> str:
       return str(value)
   ```

2. **Type hints are required**
   ```python
   # Wrong - LLM won't know parameter types
   @agent.tool
   def tool(ctx, value):
       return value
   
   # Right
   @agent.tool
   def tool(ctx: RunContext[None], value: int) -> str:
       return str(value)
   ```

3. **Dependencies must be typed in RunContext**
   ```python
   # Wrong
   @agent.tool
   def tool(ctx: RunContext) -> str:  # Missing type param
       return ctx.deps.db.query()
   
   # Right
   @agent.tool
   def tool(ctx: RunContext[Deps]) -> str:
       return ctx.deps.db.query()
   ```

4. **Docstring is the tool description**
   ```python
   # Without docstring, LLM won't understand tool
   @agent.tool
   def calculate(ctx: RunContext[None], expr: str) -> str:
       return str(eval(expr))
   
   # With docstring (shown to LLM)
   @agent.tool
   def calculate(ctx: RunContext[None], expr: str) -> str:
       """Evaluate a mathematical expression."""
       return str(eval(expr))
   ```

---

For more details, see:
- `pydantic_ai_analysis.md` - Detailed patterns
- `pydantic_ai_code_examples.md` - 20 working examples
- `pydantic_ai_architecture.md` - Design patterns
