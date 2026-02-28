# Pydantic AI - Quick Reference Code Examples

## 1. Minimal Agent Setup

```python
from pydantic_ai import Agent
from pydantic import BaseModel

# Define output structure
class Response(BaseModel):
    answer: str
    confidence: float

# Create agent
agent = Agent(
    'openai:gpt-5.2',
    output_type=Response,
)

# Run agent
result = agent.run_sync('What is 2+2?')
print(result.output)  # Response(answer='4', confidence=0.99)
```

---

## 2. Agent with Single Tool

```python
from dataclasses import dataclass
from pydantic_ai import Agent, RunContext

@dataclass
class Deps:
    multiplier: int

agent = Agent(
    'openai:gpt-5.2',
    deps_type=Deps,
)

@agent.tool
def multiply(ctx: RunContext[Deps], number: int) -> int:
    """Multiply a number by the multiplier."""
    return number * ctx.deps.multiplier

# Usage
result = agent.run_sync(
    'Multiply 5 by the configured multiplier',
    deps=Deps(multiplier=3)
)
print(result.output)  # "The result is 15"
```

---

## 3. Agent with Multiple Tools

```python
from dataclasses import dataclass
from httpx import AsyncClient
from pydantic_ai import Agent, RunContext

@dataclass
class Deps:
    client: AsyncClient

agent = Agent(
    'openai:gpt-5.2',
    deps_type=Deps,
)

@agent.tool
async def get_user(ctx: RunContext[Deps], user_id: int) -> dict:
    """Get user information."""
    resp = await ctx.deps.client.get(f'/api/users/{user_id}')
    return resp.json()

@agent.tool
async def get_posts(ctx: RunContext[Deps], user_id: int) -> list:
    """Get posts by user."""
    resp = await ctx.deps.client.get(f'/api/posts?user_id={user_id}')
    return resp.json()

# Agent can call tools in sequence
async with AsyncClient() as client:
    deps = Deps(client=client)
    result = await agent.run(
        'Get user 42 and their posts',
        deps=deps
    )
```

---

## 4. Structured Output with Validation

```python
from pydantic import BaseModel, Field
from pydantic_ai import Agent

class SearchResult(BaseModel):
    title: str = Field(description='Article title')
    url: str = Field(description='Article URL')
    relevance: float = Field(ge=0.0, le=1.0)

class SearchResults(BaseModel):
    query: str
    results: list[SearchResult]
    total_count: int

agent = Agent(
    'openai:gpt-5.2',
    output_type=SearchResults,
)

result = agent.run_sync('Search for Python tutorials')
print(result.output.total_count)
```

---

## 5. Union Output Types (Multiple Outcomes)

```python
from pydantic import BaseModel
from pydantic_ai import Agent

class Success(BaseModel):
    result: str
    confidence: float

class Error(BaseModel):
    error_message: str
    error_code: int

Response = Success | Error

agent = Agent(
    'openai:gpt-5.2',
    output_type=Response,
)

result = agent.run_sync('Perform operation')
if isinstance(result.output, Success):
    print(f'Success: {result.output.result}')
else:
    print(f'Error: {result.output.error_message}')
```

---

## 6. Tool with Error Handling

```python
from pydantic_ai import Agent, RunContext, ModelRetry

agent = Agent('openai:gpt-5.2')

@agent.tool
def validate_email(ctx: RunContext[None], email: str) -> str:
    """Validate an email address."""
    if '@' not in email:
        raise ModelRetry('Invalid email format')
    return 'valid'

result = agent.run_sync('Is test@example.com valid?')
# Agent will automatically retry if validation fails
```

---

## 7. Dynamic System Prompt

```python
from dataclasses import dataclass
from pydantic_ai import Agent, RunContext
from datetime import date

@dataclass
class Deps:
    user_name: str
    today: date

agent = Agent(
    'openai:gpt-5.2',
    deps_type=Deps,
)

@agent.system_prompt
async def system_prompt(ctx: RunContext[Deps]) -> str:
    return f"You're helping {ctx.deps.user_name}. Today is {ctx.deps.today}"

result = agent.run_sync(
    'What day is it?',
    deps=Deps(user_name='Alice', today=date.today())
)
```

---

## 8. Dynamic Instructions

```python
from dataclasses import dataclass
from pydantic_ai import Agent, RunContext

@dataclass
class Deps:
    language: str

agent = Agent('openai:gpt-5.2', deps_type=Deps)

@agent.instructions
def language_instructions(ctx: RunContext[Deps]) -> str:
    return f"Respond in {ctx.deps.language}"

result = agent.run_sync(
    'Hello, how are you?',
    deps=Deps(language='French')
)
```

---

## 9. Output Validation

```python
from pydantic import BaseModel
from pydantic_ai import Agent, RunContext, ModelRetry

class Article(BaseModel):
    title: str
    content: str

agent = Agent(
    'openai:gpt-5.2',
    output_type=Article,
)

@agent.output_validator
async def validate_article(ctx: RunContext[None], article: Article) -> Article:
    if len(article.content) < 100:
        raise ModelRetry('Article must be at least 100 characters')
    return article

result = agent.run_sync('Write an article about Python')
```

---

## 10. Tool Returning Pydantic Model

```python
from pydantic import BaseModel
from pydantic_ai import Agent, RunContext
from dataclasses import dataclass

class UserData(BaseModel):
    id: int
    name: str
    email: str

@dataclass
class Deps:
    db: DatabaseConnection

agent = Agent('openai:gpt-5.2', deps_type=Deps)

@agent.tool
async def get_user(ctx: RunContext[Deps], user_id: int) -> UserData:
    """Get user by ID."""
    user_dict = await ctx.deps.db.query(
        f'SELECT * FROM users WHERE id = {user_id}'
    )
    return UserData(**user_dict)

result = agent.run_sync('Get user 1', deps=Deps(db=my_db))
```

---

## 11. Streaming Results

```python
from pydantic_ai import Agent

agent = Agent('openai:gpt-5.2')

async def stream_example():
    async with agent.run_stream('Write a poem') as response:
        async for chunk in response.stream_output(debounce_by=0.01):
            print(chunk, end='', flush=True)

# Or get final output
async with agent.run_stream('Write a poem') as response:
    result = await response.get_output()
    print(result)
```

---

## 12. Message History (Conversation)

```python
from pydantic_ai import Agent, ModelMessage

agent = Agent('openai:gpt-5.2')
message_history: list[ModelMessage] | None = None

# First turn
result1 = agent.run_sync('What is 2+2?')
print(result1.output)

# Second turn with history
message_history = result1.all_messages()
result2 = agent.run_sync(
    'What about 3+3?',
    message_history=message_history
)
print(result2.output)
```

---

## 13. Multi-Agent Delegation

```python
from pydantic import BaseModel
from pydantic_ai import Agent, RunContext

class ExtractedData(BaseModel):
    name: str
    email: str

# Sub-agent for extraction
extractor = Agent(
    'openai:gpt-5.2',
    output_type=ExtractedData,
)

# Main agent
main_agent = Agent('openai:gpt-5.2')

@main_agent.tool
async def extract_contact(ctx: RunContext[None], text: str) -> ExtractedData:
    """Extract contact info from text."""
    result = await extractor.run(
        f'Extract contact from: {text}',
        usage=ctx.usage  # Track usage
    )
    return result.output

result = main_agent.run_sync(
    'Extract contact from this email...'
)
```

---

## 14. Usage Tracking

```python
from pydantic_ai import Agent, RunUsage

agent = Agent('openai:gpt-5.2')
usage = RunUsage()

result = agent.run_sync(
    'Explain quantum computing',
    usage=usage
)

print(f"Requests: {usage.requests}")
print(f"Tokens: {usage.tokens}")
```

---

## 15. Retries Configuration

```python
from pydantic_ai import Agent

agent = Agent(
    'openai:gpt-5.2',
    retries=5,  # Retry up to 5 times on errors
)

result = agent.run_sync('Some task')
# Agent will automatically retry on ModelRetry exceptions
```

---

## 16. Type-Safe Dependency Injection

```python
from dataclasses import dataclass
from typing import Optional
from pydantic_ai import Agent, RunContext

@dataclass
class AppContext:
    database: DatabaseConnection
    cache: CacheClient
    user_id: Optional[int] = None
    
    def is_authenticated(self) -> bool:
        return self.user_id is not None

agent = Agent('openai:gpt-5.2', deps_type=AppContext)

@agent.tool
def get_user_profile(ctx: RunContext[AppContext]) -> dict:
    """Get current user profile."""
    if not ctx.deps.is_authenticated():
        raise ValueError('Not authenticated')
    return ctx.deps.database.get_user(ctx.deps.user_id)

# Usage with context
context = AppContext(
    database=create_db(),
    cache=create_cache(),
    user_id=123
)
result = agent.run_sync('Get my profile', deps=context)
```

---

## 17. Tool with Constrained Types

```python
from typing import Literal, Annotated
from annotated_types import MinLen, MaxLen
from pydantic import BaseModel
from pydantic_ai import Agent

class Response(BaseModel):
    status: Literal['success', 'failure', 'pending']
    message: Annotated[str, MinLen(1), MaxLen(1000)]

agent = Agent(
    'openai:gpt-5.2',
    output_type=Response,
)

# Model will validate these constraints
result = agent.run_sync('Process request')
```

---

## 18. Plain Synchronous Agent

```python
from pydantic_ai import Agent

agent = Agent(
    'openai:gpt-5.2',
    instructions='You are a helpful assistant',
)

# Synchronous run
result = agent.run_sync('What is Python?')
print(result.output)
```

---

## 19. Async Agent

```python
import asyncio
from pydantic_ai import Agent

agent = Agent('openai:gpt-5.2')

async def main():
    result = await agent.run('What is Python?')
    print(result.output)

asyncio.run(main())
```

---

## 20. Complete Example: Weather Agent

```python
import asyncio
from dataclasses import dataclass
from httpx import AsyncClient
from pydantic import BaseModel, Field
from pydantic_ai import Agent, RunContext

class Weather(BaseModel):
    location: str
    temperature: int = Field(description='Temperature in Celsius')
    condition: str
    humidity: int

@dataclass
class Deps:
    http_client: AsyncClient

weather_agent = Agent(
    'openai:gpt-5.2',
    deps_type=Deps,
    output_type=Weather,
    instructions='Provide weather information.',
)

@weather_agent.tool
async def get_coordinates(
    ctx: RunContext[Deps],
    location: str
) -> tuple[float, float]:
    """Get coordinates for a location."""
    resp = await ctx.deps.http_client.get(
        'https://api.example.com/geocode',
        params={'location': location}
    )
    data = resp.json()
    return (data['lat'], data['lng'])

@weather_agent.tool
async def get_weather_data(
    ctx: RunContext[Deps],
    lat: float,
    lng: float
) -> dict:
    """Get weather data for coordinates."""
    resp = await ctx.deps.http_client.get(
        'https://api.example.com/weather',
        params={'lat': lat, 'lng': lng}
    )
    return resp.json()

async def main():
    async with AsyncClient() as client:
        deps = Deps(http_client=client)
        result = await weather_agent.run(
            'What is the weather in London?',
            deps=deps
        )
        print(result.output)

asyncio.run(main())
```

---

## Key Patterns at a Glance

| Pattern | Use Case | Example |
|---------|----------|---------|
| `@agent.tool` | Register LLM-accessible function | Database queries, API calls |
| `RunContext` | Access dependencies in tools | `ctx.deps.client.get()` |
| `output_type` | Validate agent response | `Pydantic BaseModel` |
| `deps_type` | Type agent dependencies | `@dataclass` |
| `@agent.system_prompt` | Dynamic LLM instruction | User-specific context |
| `@agent.instructions` | Dynamic task instructions | Context-specific guidance |
| `@agent.output_validator` | Validate final output | Ensure correctness |
| `ModelRetry` | Signal error to LLM | Retry with new approach |
| `run_stream()` | Stream results | Real-time output |
| `message_history` | Maintain conversation | Multi-turn dialogue |

