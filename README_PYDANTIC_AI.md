# Pydantic AI Analysis - Complete Reference

This directory contains a comprehensive analysis of Pydantic AI agent implementations, extracted from the official repository and community examples.

## Files Included

### 1. pydantic_ai_analysis.md
**Comprehensive Guide** - Deep dive into Pydantic AI patterns and examples

Contents:
- Core concepts and framework overview
- 6 different agent tool definition patterns with full examples
- Pydantic model patterns for I/O
- Tool definition core patterns (sync, async, validation, structured)
- Dependency injection patterns
- 7 working example summaries with file paths
- Advanced features (dynamic prompts, validators, retries)
- Key takeaways and best practices

**File Size**: ~18KB of detailed content

### 2. pydantic_ai_code_examples.md
**Quick Reference** - 20 practical code examples

Contents:
- Minimal agent setup
- Single and multiple tool agents
- Structured output with validation
- Union output types
- Error handling patterns
- Dynamic system prompts and instructions
- Output validation
- Streaming results
- Message history (conversation)
- Multi-agent delegation
- Usage tracking
- Complete weather agent example
- Key patterns reference table

**File Size**: ~11KB of working code snippets

### 3. pydantic_ai_architecture.md
**Design Patterns & Architecture** - System design and principles

Contents:
- Overall architecture diagram
- 5 core components explained
- Execution flow walkthrough
- 5 key design patterns with code
- Design principles (type safety, DI, validation)
- Tool definition decision tree
- Common agent architectures (simple, hierarchical, pipeline)
- Error handling strategy
- Performance considerations
- Testing patterns
- Best practices

**File Size**: ~10KB of architectural guidance

---

## Key Findings

### Tool Definition Pattern
Pydantic AI uses a decorator-based approach:

```python
@agent.tool
async def my_tool(ctx: RunContext[DepsType], arg: str) -> Result:
    """Tool description for LLM."""
    return result
```

**Why this works**:
- Type hints → JSON schema for LLM
- Docstring → tool description for LLM
- `ctx.deps` → access to injected dependencies
- Return type → result validation

### Pydantic Models for Structure
Agent outputs and inputs are Pydantic models:

```python
class AgentOutput(BaseModel):
    result: str
    confidence: float = Field(ge=0.0, le=1.0)

agent = Agent('openai:gpt-5.2', output_type=AgentOutput)
```

**Benefits**:
- Automatic validation
- JSON schema generation
- IDE type checking
- Field descriptions for LLM

### Dependency Injection Pattern
Type-safe context passing:

```python
@dataclass
class Deps:
    db: DatabaseConnection
    client: AsyncClient

agent = Agent('openai:gpt-5.2', deps_type=Deps)

# Access in tools
@agent.tool
def query(ctx: RunContext[Deps], sql: str) -> list:
    return ctx.deps.db.execute(sql)
```

### Error Handling
Graceful LLM-aware error handling:

```python
@agent.tool
def validate(ctx: RunContext[Deps], value: int) -> str:
    if not (0 <= value <= 100):
        raise ModelRetry('Value must be 0-100')  # Tells LLM to retry
    return 'valid'
```

---

## Real-World Examples Analyzed

1. **Bank Support Agent** - Structured output, database access, risk assessment
2. **Weather Agent** - Multiple tool chaining, HTTP client dependency
3. **Data Analyst** - State management, dataset loading, SQL execution
4. **Flight Booking** - Multi-agent orchestration, output validation
5. **RAG System** - Vector embeddings, PostgreSQL queries, observability
6. **SQL Generator** - Database validation, AsyncPG integration
7. **Chat Application** - Message history, streaming, FastAPI

---

## Architecture Overview

```
User Application
    │
    ├─→ Agent (orchestrator)
    │   ├─→ @agent.tool (functions)
    │   ├─→ output_type (Pydantic model)
    │   └─→ deps_type (dependencies)
    │
    ├─→ LLM (OpenAI, Anthropic, Gemini, etc.)
    │
    └─→ Dependencies
        ├─→ Database
        ├─→ API clients
        ├─→ Services
        └─→ Config
```

---

## Quick Start

### Minimal Agent
```python
from pydantic_ai import Agent
from pydantic import BaseModel

class Response(BaseModel):
    answer: str

agent = Agent('openai:gpt-5.2', output_type=Response)
result = agent.run_sync('What is 2+2?')
```

### Agent with Tool
```python
from pydantic_ai import Agent, RunContext

agent = Agent('openai:gpt-5.2')

@agent.tool
def calculate(ctx: RunContext[None], expr: str) -> str:
    """Calculate a math expression."""
    return str(eval(expr))

result = agent.run_sync('What is 2+2?')
```

### Agent with Dependencies
```python
from dataclasses import dataclass
from pydantic_ai import Agent, RunContext

@dataclass
class Deps:
    multiplier: int

agent = Agent('openai:gpt-5.2', deps_type=Deps)

@agent.tool
def multiply(ctx: RunContext[Deps], num: int) -> int:
    return num * ctx.deps.multiplier

result = agent.run_sync('Multiply 5', deps=Deps(multiplier=3))
```

---

## Key Concepts Summary

| Concept | Purpose | Example |
|---------|---------|---------|
| **Agent** | Main orchestrator | `Agent('openai:gpt-5.2')` |
| **@agent.tool** | LLM-callable function | Register custom tools |
| **RunContext** | Access to context | `ctx.deps`, `ctx.usage` |
| **deps_type** | Typed dependencies | `@dataclass class Deps` |
| **output_type** | Response validation | `Pydantic BaseModel` |
| **@system_prompt** | Dynamic LLM instructions | Context-aware prompts |
| **@output_validator** | Validate final output | Business rule enforcement |
| **ModelRetry** | Signal LLM to retry | Graceful error recovery |

---

## Repository Information

- **Official Repo**: https://github.com/pydantic/pydantic-ai
- **Documentation**: https://ai.pydantic.dev/
- **Examples Location**: `/examples/pydantic_ai_examples/` in repository
- **License**: MIT
- **Latest Version**: Check PyPI (pydantic-ai)

---

## How to Use These Documents

1. **Start with `pydantic_ai_code_examples.md`** for quick, practical patterns
2. **Reference `pydantic_ai_analysis.md`** for deep understanding of each pattern
3. **Consult `pydantic_ai_architecture.md`** for system design decisions

### For Specific Scenarios

- **Need to build an agent?** → Start with examples 1-3 in code_examples.md
- **Working with database?** → See bank_support.py and data_analyst.py sections
- **Building API integration?** → See weather_agent.py and RAG examples
- **Designing multi-agent system?** → See flight_booking.py and architecture.md
- **Adding validation?** → See error handling patterns in analysis.md
- **Testing agents?** → See testing patterns in architecture.md

---

## Extracted From

- **Repository**: pydantic/pydantic-ai (GitHub)
- **Files Analyzed**: 
  - bank_support.py
  - weather_agent.py
  - flight_booking.py
  - data_analyst.py
  - roulette_wheel.py
  - rag.py
  - sql_gen.py
  - chat_app.py
  - Plus documentation and source modules

- **Analysis Date**: February 2026
- **Framework Version**: Current (check PyPI for latest)

---

## Additional Resources

- **Pydantic Documentation**: https://docs.pydantic.dev/
- **OpenAI Docs**: https://platform.openai.com/docs/
- **Anthropic Docs**: https://docs.anthropic.com/
- **Pydantic Logfire**: https://pydantic.dev/logfire
- **Model Context Protocol**: https://modelcontextprotocol.io/

---

Generated with comprehensive repository analysis and working code examples.
