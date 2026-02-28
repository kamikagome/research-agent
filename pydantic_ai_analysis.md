# Pydantic AI Agent Implementation Patterns - Comprehensive Analysis

**Repository**: [https://github.com/pydantic/pydantic-ai](https://github.com/pydantic/pydantic-ai)  
**Documentation**: [https://ai.pydantic.dev/](https://ai.pydantic.dev/)  
**Framework Focus**: GenAI Agent Framework with Pydantic Validation

---

## 1. Core Concepts

### What is Pydantic AI?

Pydantic AI is a Python agent framework built by the Pydantic team that combines:
- Type-safe agent development with Pydantic models
- Model-agnostic LLM support (OpenAI, Anthropic, Gemini, etc.)
- Structured input/output validation
- Dependency injection for tools and context
- Seamless observability with OpenTelemetry

### Why Pydantic Models for Agents?

1. **Validation**: Automatic validation of agent inputs/outputs
2. **Type Safety**: Full IDE support and type checking
3. **Schema Generation**: Automatic JSON schema for LLM tool definitions
4. **Documentation**: Self-documenting code through type hints

---

## 2. Agent Tool Definition Patterns

### 2.1 Basic Tool Registration

**File**: `/tmp/pydantic-ai-repo/examples/pydantic_ai_examples/bank_support.py`

```python
from pydantic_ai import Agent, RunContext
from pydantic import BaseModel
from dataclasses import dataclass

# Define agent dependencies
@dataclass
class SupportDependencies:
    customer_id: int
    db: DatabaseConn

# Define agent output structure
class SupportOutput(BaseModel):
    support_advice: str
    """Advice returned to the customer"""
    block_card: bool
    """Whether to block their card or not"""
    risk: int
    """Risk level of query (1-10)"""

# Create agent with typed dependencies and output
support_agent = Agent(
    'openai:gpt-5.2',
    deps_type=SupportDependencies,
    output_type=SupportOutput,
    instructions=(
        'You are a support agent in our bank, give the '
        'customer support and judge the risk level of their query.'
    ),
)

# Register a tool via decorator
@support_agent.tool
async def customer_balance(ctx: RunContext[SupportDependencies]) -> str:
    """Returns the customer's current account balance."""
    balance = await ctx.deps.db.customer_balance(
        id=ctx.deps.customer_id,
    )
    return f'${balance:.2f}'

# Run the agent
result = support_agent.run_sync('What is my balance?', deps=deps)
print(result.output)
# Output: SupportOutput(
#   support_advice='Hello John, your balance is $123.45.',
#   block_card=False,
#   risk=1
# )
```

**Key Pattern Elements**:
- `deps_type`: Dataclass defining agent dependencies (database connections, config, etc.)
- `output_type`: Pydantic BaseModel defining structured agent response
- `@agent.tool` decorator: Registers async/sync functions as tools
- `RunContext[DepsType]`: Provides access to dependencies and usage tracking

---

### 2.2 Multiple Tool Example

**File**: `/tmp/pydantic-ai-repo/examples/pydantic_ai_examples/weather_agent.py`

```python
from dataclasses import dataclass
from httpx import AsyncClient
from pydantic import BaseModel
from pydantic_ai import Agent, RunContext

@dataclass
class Deps:
    client: AsyncClient

weather_agent = Agent(
    'openai:gpt-5-mini',
    instructions='Be concise, reply with one sentence.',
    deps_type=Deps,
    retries=2,
)

class LatLng(BaseModel):
    lat: float
    lng: float

# First tool - get coordinates
@weather_agent.tool
async def get_lat_lng(ctx: RunContext[Deps], location_description: str) -> LatLng:
    """Get the latitude and longitude of a location.
    
    Args:
        ctx: The context.
        location_description: A description of a location.
    """
    r = await ctx.deps.client.get(
        'https://demo-endpoints.pydantic.workers.dev/latlng',
        params={'location': location_description},
    )
    r.raise_for_status()
    return LatLng.model_validate_json(r.content)

# Second tool - get weather
@weather_agent.tool
async def get_weather(ctx: RunContext[Deps], lat: float, lng: float) -> dict[str, Any]:
    """Get the weather at a location.
    
    Args:
        ctx: The context.
        lat: Latitude of the location.
        lng: Longitude of the location.
    """
    # Multiple async operations
    temp_response, descr_response = await asyncio.gather(
        ctx.deps.client.get(
            'https://demo-endpoints.pydantic.workers.dev/number',
            params={'min': 10, 'max': 30},
        ),
        ctx.deps.client.get(
            'https://demo-endpoints.pydantic.workers.dev/weather',
            params={'lat': lat, 'lng': lng},
        ),
    )
    temp_response.raise_for_status()
    descr_response.raise_for_status()
    return {
        'temperature': f'{temp_response.text} °C',
        'description': descr_response.text,
    }

# Agent calls tools in sequence
result = await weather_agent.run(
    'What is the weather like in London and in Wiltshire?', deps=deps
)
```

**Key Pattern Elements**:
- Multiple decorated `@agent.tool` methods
- Each tool has a docstring (used as LLM description)
- Type hints on all parameters (converted to JSON schema)
- Returns typed data (Pydantic models or primitives)
- Agent autonomously chains tool calls

---

### 2.3 Tools with Validation and Context

**File**: `/tmp/pydantic-ai-repo/examples/pydantic_ai_examples/data_analyst.py`

```python
from dataclasses import dataclass, field
from pydantic_ai import Agent, ModelRetry, RunContext

@dataclass
class AnalystAgentDeps:
    output: dict[str, pd.DataFrame] = field(default_factory=dict[str, pd.DataFrame])
    
    def store(self, value: pd.DataFrame) -> str:
        """Store output and return reference like Out[1]"""
        ref = f'Out[{len(self.output) + 1}]'
        self.output[ref] = value
        return ref
    
    def get(self, ref: str) -> pd.DataFrame:
        if ref not in self.output:
            raise ModelRetry(
                f'Error: {ref} is not valid. Check previous messages and try again.'
            )
        return self.output[ref]

analyst_agent = Agent(
    'openai:gpt-5.2',
    deps_type=AnalystAgentDeps,
    instructions='You are a data analyst...',
)

@analyst_agent.tool
def load_dataset(
    ctx: RunContext[AnalystAgentDeps],
    path: str,
    split: str = 'train',
) -> str:
    """Load dataset from huggingface."""
    builder = datasets.load_dataset_builder(path)
    splits: dict[str, datasets.SplitInfo] = builder.info.splits or {}
    
    if split not in splits:
        raise ModelRetry(
            f'{split} is not valid. Valid: {",".join(splits.keys())}'
        )
    
    # ... load logic ...
    ref = ctx.deps.store(dataframe)
    return f'Loaded as {ref}'

@analyst_agent.tool
def run_duckdb(
    ctx: RunContext[AnalystAgentDeps], 
    dataset: str, 
    sql: str
) -> str:
    """Run DuckDB SQL query on DataFrame."""
    data = ctx.deps.get(dataset)
    result = duckdb.query_df(df=data, virtual_table_name='dataset', sql_query=sql)
    ref = ctx.deps.store(result.df())
    return f'Result is {ref}'

# Agent maintains state in deps
result = analyst_agent.run_sync(
    'Count negative comments in cornell-movie-review-data/rotten_tomatoes',
    deps=deps,
)
```

**Key Pattern Elements**:
- `ModelRetry`: Raises error that tells LLM to retry with different approach
- Mutable `deps` object: Maintains state across tool calls
- Tool chaining: Tools reference outputs from previous tools
- Error handling: Graceful validation errors

---

### 2.4 Tool for Simple Queries

**File**: `/tmp/pydantic-ai-repo/examples/pydantic_ai_examples/roulette_wheel.py`

```python
from dataclasses import dataclass
from typing import Literal
from pydantic_ai import Agent, RunContext

@dataclass
class Deps:
    winning_number: int

roulette_agent = Agent(
    'groq:llama-3.3-70b-versatile',
    deps_type=Deps,
    retries=3,
    output_type=bool,
    system_prompt=(
        'Use the `roulette_wheel` function to determine if customer won.'
    ),
)

@roulette_agent.tool
async def roulette_wheel(
    ctx: RunContext[Deps], square: int
) -> Literal['winner', 'loser']:
    """Check if the bet square is a winner.
    
    Args:
        ctx: The context containing the winning number.
        square: The number the player bet on.
    """
    return 'winner' if square == ctx.deps.winning_number else 'loser'

# Usage
async def main():
    winning_number = 18
    deps = Deps(winning_number=winning_number)
    
    async with roulette_agent.run_stream(
        'Put my money on square eighteen', deps=deps
    ) as response:
        result = await response.get_output()
        print('Bet on 18:', result)

# Streaming support
asyncio.run(main())
```

**Key Pattern Elements**:
- `Literal` return types for constrained responses
- `run_stream()` for streaming results
- Simple synchronous tool logic
- Type safety with Literal unions

---

### 2.5 Multi-Agent Orchestration

**File**: `/tmp/pydantic-ai-repo/examples/pydantic_ai_examples/flight_booking.py` (excerpt)

```python
from dataclasses import dataclass
from pydantic import BaseModel, Field
from pydantic_ai import Agent, RunContext, ModelRetry

class FlightDetails(BaseModel):
    """Details of the most suitable flight."""
    flight_number: str
    price: int
    origin: str = Field(description='Three-letter airport code')
    destination: str = Field(description='Three-letter airport code')
    date: datetime.date

@dataclass
class Deps:
    web_page_text: str
    req_origin: str
    req_destination: str
    req_date: datetime.date

# Main agent that orchestrates
search_agent = Agent[Deps, FlightDetails | NoFlightFound](
    'openai:gpt-5.2',
    output_type=FlightDetails | NoFlightFound,
    retries=4,
    system_prompt='Your job is to find the cheapest flight...',
)

# Sub-agent for extraction
extraction_agent = Agent(
    'openai:gpt-5.2',
    output_type=list[FlightDetails],
    system_prompt='Extract all flight details from given text.',
)

# Main agent delegates to sub-agent
@search_agent.tool
async def extract_flights(ctx: RunContext[Deps]) -> list[FlightDetails]:
    """Get details of all flights."""
    # Pass usage tracking to sub-agent
    result = await extraction_agent.run(
        ctx.deps.web_page_text, 
        usage=ctx.usage
    )
    logfire.info('found {flight_count} flights', flight_count=len(result.output))
    return result.output

# Output validation with retry
@search_agent.output_validator
async def validate_output(
    ctx: RunContext[Deps], 
    output: FlightDetails | NoFlightFound
) -> FlightDetails | NoFlightFound:
    """Validate flight meets constraints."""
    if isinstance(output, NoFlightFound):
        return output
    
    errors: list[str] = []
    if output.origin != ctx.deps.req_origin:
        errors.append(f'Should have origin {ctx.deps.req_origin}')
    if output.destination != ctx.deps.req_destination:
        errors.append(f'Should have destination {ctx.deps.req_destination}')
    if output.date != ctx.deps.req_date:
        errors.append(f'Should be on {ctx.deps.req_date}')
    
    if errors:
        raise ModelRetry('\n'.join(errors))
    else:
        return output
```

**Key Pattern Elements**:
- Union types for multiple possible outputs
- Sub-agent delegation with `await extraction_agent.run()`
- Output validation with `@output_validator`
- Usage tracking across agent calls
- `ModelRetry` for constraint violations

---

### 2.6 Tool with Database Access (RAG)

**File**: `/tmp/pydantic-ai-repo/examples/pydantic_ai_examples/rag.py` (excerpt)

```python
from dataclasses import dataclass
from pydantic_ai import Agent, RunContext
import asyncpg
from openai import AsyncOpenAI

@dataclass
class Deps:
    openai: AsyncOpenAI
    pool: asyncpg.Pool

agent = Agent('openai:gpt-5.2', deps_type=Deps)

@agent.tool
async def retrieve(context: RunContext[Deps], search_query: str) -> str:
    """Retrieve documentation sections based on search query.
    
    Args:
        context: The call context.
        search_query: The search query.
    """
    # Generate embedding for search
    with logfire.span(
        'create embedding for {search_query=}', search_query=search_query
    ):
        embedding = await context.deps.openai.embeddings.create(
            input=search_query,
            model='text-embedding-3-small',
        )
    
    assert len(embedding.data) == 1
    embedding_vector = embedding.data[0].embedding
    
    # Vector similarity search in PostgreSQL
    embedding_json = pydantic_core.to_json(embedding_vector).decode()
    rows = await context.deps.pool.fetch(
        'SELECT url, title, content FROM doc_sections '
        'ORDER BY embedding <-> $1 LIMIT 8',
        embedding_json,
    )
    
    # Format results
    return '\n\n'.join(
        f'# {row["title"]}\nURL:{row["url"]}\n\n{row["content"]}\n'
        for row in rows
    )

# Usage in agent
async def run_agent(question: str):
    openai = AsyncOpenAI()
    async with database_connect(False) as pool:
        deps = Deps(openai=openai, pool=pool)
        answer = await agent.run(question, deps=deps)
    print(answer.output)
```

**Key Pattern Elements**:
- Vector embeddings from OpenAI
- PostgreSQL with pgvector for similarity search
- Dependency management for multiple services
- Tool spans for observability

---

## 3. Pydantic Model Patterns for Agent I/O

### 3.1 Simple Output Models

```python
from pydantic import BaseModel, Field

class OutputModel(BaseModel):
    """Agent response structure."""
    result: str
    confidence: float = Field(ge=0.0, le=1.0)
    explanation: str

agent = Agent('openai:gpt-5.2', output_type=OutputModel)
```

### 3.2 Union Types for Multiple Outcomes

```python
class Success(BaseModel):
    """Successful query response."""
    sql_query: str
    explanation: str

class InvalidRequest(BaseModel):
    """Query was invalid."""
    error_message: str

Response = Success | InvalidRequest
agent = Agent('openai:gpt-5.2', output_type=Response)
```

### 3.3 Complex Nested Models

```python
class FlightDetails(BaseModel):
    flight_number: str
    price: int
    origin: str = Field(description='Three-letter airport code')
    destination: str = Field(description='Three-letter airport code')
    date: datetime.date

class BookingResponse(BaseModel):
    flights: list[FlightDetails]
    selected_flight: FlightDetails
    seat_preference: Optional[SeatPreference] = None
```

### 3.4 Using Annotated Types for Constraints

```python
from typing import Annotated
from annotated_types import MinLen

class Success(BaseModel):
    sql_query: Annotated[str, MinLen(1)]  # Must be non-empty
    explanation: str = Field(description='Explanation as markdown')
```

---

## 4. Tool Definition Core Patterns

### Pattern 1: Synchronous Tool

```python
@agent.tool
def simple_tool(ctx: RunContext[DepsType], arg1: str, arg2: int) -> str:
    """Tool description shown to LLM.
    
    Args:
        ctx: Dependency context
        arg1: First argument
        arg2: Second argument
    """
    return f"Result: {arg1} {arg2}"
```

### Pattern 2: Async Tool

```python
@agent.tool
async def async_tool(ctx: RunContext[DepsType], query: str) -> str:
    """Async tool with I/O operations."""
    result = await ctx.deps.client.get(f'/api/{query}')
    return result.text
```

### Pattern 3: Tool with Error Handling

```python
@agent.tool
async def validated_tool(ctx: RunContext[DepsType], value: int) -> str:
    """Tool with validation."""
    if not (0 <= value <= 100):
        raise ModelRetry('Value must be 0-100')
    
    result = await process(value)
    return result
```

### Pattern 4: Tool Returning Pydantic Model

```python
@agent.tool
async def structured_tool(ctx: RunContext[DepsType], id: str) -> UserData:
    """Returns structured data."""
    user = await ctx.deps.db.get_user(id)
    return UserData(**user)
```

### Pattern 5: Tool with Type Hints

```python
from typing import Literal, TypeAlias

Result: TypeAlias = Literal['success', 'failure']

@agent.tool
def typed_tool(ctx: RunContext[DepsType], status: str) -> Result:
    """Tool with constrained return type."""
    return 'success' if status == 'ok' else 'failure'
```

---

## 5. Dependency Injection Patterns

### Pattern 1: Simple Dependencies

```python
@dataclass
class Deps:
    user_id: int
    api_key: str

agent = Agent(
    'openai:gpt-5.2',
    deps_type=Deps,
)

result = agent.run_sync('Get my data', deps=Deps(user_id=123, api_key='secret'))
```

### Pattern 2: Stateful Dependencies

```python
@dataclass
class Deps:
    state: dict = field(default_factory=dict)
    counter: int = 0
    
    def increment(self) -> int:
        self.counter += 1
        return self.counter

@agent.tool
def increment_counter(ctx: RunContext[Deps]) -> str:
    count = ctx.deps.increment()
    return f'Count is {count}'
```

### Pattern 3: Service Injection

```python
@dataclass
class Deps:
    db: DatabaseConnection
    cache: Redis
    client: AsyncClient

agent = Agent('openai:gpt-5.2', deps_type=Deps)

result = await agent.run(
    'Query my data',
    deps=Deps(
        db=create_db_connection(),
        cache=Redis(),
        client=AsyncClient(),
    )
)
```

---

## 6. Working Examples Summary

### Example 1: Bank Support Agent
**File**: `/tmp/pydantic-ai-repo/examples/pydantic_ai_examples/bank_support.py`

- Simple structured output
- Database tool access
- Customer context via dependencies
- Risk assessment

### Example 2: Weather Agent
**File**: `/tmp/pydantic-ai-repo/examples/pydantic_ai_examples/weather_agent.py`

- Multiple tool chaining
- HTTP client dependency
- Coordinate and weather lookups
- Natural language output

### Example 3: Data Analyst
**File**: `/tmp/pydantic-ai-repo/examples/pydantic_ai_examples/data_analyst.py`

- State management in dependencies
- Dataset loading tool
- SQL generation and execution
- Error handling with ModelRetry

### Example 4: Flight Booking
**File**: `/tmp/pydantic-ai-repo/examples/pydantic_ai_examples/flight_booking.py`

- Multi-agent orchestration
- Union output types
- Output validation
- Usage tracking

### Example 5: RAG (Retrieval-Augmented Generation)
**File**: `/tmp/pydantic-ai-repo/examples/pydantic_ai_examples/rag.py`

- Vector embeddings
- Database queries
- Observability with logfire
- Multi-service dependencies

### Example 6: SQL Generation
**File**: `/tmp/pydantic-ai-repo/examples/pydantic_ai_examples/sql_gen.py`

- Database validation
- Output validators
- Error handling
- AsyncPG integration

### Example 7: Chat Application
**File**: `/tmp/pydantic-ai-repo/examples/pydantic_ai_examples/chat_app.py`

- Message history management
- Streaming responses
- FastAPI integration
- Message serialization

---

## 7. Advanced Features

### 7.1 System Prompts (Dynamic)

```python
@agent.system_prompt
async def system_prompt() -> str:
    return f"Today is {date.today()}"

@agent.system_prompt
async def dynamic_system_prompt(ctx: RunContext[Deps]) -> str:
    return f"User is {ctx.deps.user_name}"
```

### 7.2 Instructions (Dynamic)

```python
@agent.instructions
async def add_context(ctx: RunContext[Deps]) -> str:
    customer_name = await ctx.deps.db.get_name(ctx.deps.customer_id)
    return f"Customer name is {customer_name}"
```

### 7.3 Output Validation

```python
@agent.output_validator
async def validate_output(
    ctx: RunContext[Deps], 
    output: OutputModel
) -> OutputModel:
    if len(output.text) > 1000:
        raise ModelRetry("Response too long")
    return output
```

### 7.4 Retries

```python
agent = Agent(
    'openai:gpt-5.2',
    retries=3,  # Retry up to 3 times on errors
    output_type=ResponseModel,
)
```

---

## 8. Key Takeaways

1. **Tool Definition**:
   - Use `@agent.tool` decorator
   - First parameter is `RunContext[DepsType]`
   - Docstrings become LLM descriptions
   - Type hints become JSON schema

2. **Dependency Injection**:
   - `deps_type` parameter defines dependency structure
   - Dataclasses or Pydantic models work
   - Passed to agent via `deps=` parameter
   - Accessed in tools via `ctx.deps`

3. **Pydantic Models**:
   - `output_type` defines expected response structure
   - Union types allow multiple outcomes
   - Field descriptions improve LLM accuracy
   - Automatic validation of agent output

4. **Error Handling**:
   - `ModelRetry` tells LLM to retry
   - Type hints enforce constraints
   - Output validators catch issues
   - Graceful degradation patterns

5. **Scalability**:
   - Multi-agent delegation
   - Tool chaining and orchestration
   - Observability with logfire
   - Production-ready error handling

---

## 9. Resources

- **Official Documentation**: [https://ai.pydantic.dev/](https://ai.pydantic.dev/)
- **GitHub Repository**: [https://github.com/pydantic/pydantic-ai](https://github.com/pydantic/pydantic-ai)
- **Agent Docs**: [https://ai.pydantic.dev/agents/](https://ai.pydantic.dev/agents/)
- **Tools Docs**: [https://ai.pydantic.dev/tools/](https://ai.pydantic.dev/tools/)
- **Examples**: All examples are in `/examples/pydantic_ai_examples/` directory
